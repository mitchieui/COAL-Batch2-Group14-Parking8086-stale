TITLE Parking Lot Ticketing and Fee Calculator
; COAL Batch 2 (Group 14)
; Parking Lot Ticketing and Fee Calculator
; 
; Antolin, Anicah Kim
; Bon, Armon Andrei
; Montales, Mitch N.
;   


.MODEL SMALL
.STACK 0200H

; lot capacity and billing rules
MAX_SLOTS       EQU 10          ; displayed slots 1-10
PLATE_SIZE      EQU 12          ; slots can hold visible characters
MIN_ID          EQU 1001
MAX_ID          EQU 9999
MAX_HOUR        EQU 23
HOURS_PER_DAY   EQU 24
NORMAL_HOURS    EQU 8           ; same-day parking, costs extra after 8 hours
EXTRA_FEE       EQU 150         ; charge once for a long or overnight stay
INPUT_BUF_CAP   EQU 16          ; input buffer
COLON_CHAR      EQU 3AH         ; keep label padding 

.DATA
TICKET_IDS      DW 10 DUP(0)    ; Active ID or 0 = the slot is free
PLATE_STRS      DB 120 DUP(' ') ; pad short plates or names with spaces
VEH_TYPE        DB 10 DUP(0)    ; 1 = motorcycle, 2 = sedan, 3 = suv or van
ENTRY_HOUR      DB 10 DUP(0)    ; arrival hour, 0-23

; each run starts a new daily report
; rates and counts follow the vehicle codes in order
; bx = (type - 1) * 2 gives the byte offset of each word
HOURLY_RATES    DW 30, 50, 80
OCCUPIED_SLOTS  DW 0            ; vehicles in the lot
VEHICLES_SERVED DW 0            ; includes vehicles still in the lot
TYPE_COUNT      DW 0, 0, 0      ; entries by vehicle type
TOTAL_REVENUE   DW 0            ; total revenue
REVENUE_HI      DW 0            ; high 16 bits of the same total revenue

; holds the new ticket here until all fields are valid
; a bad entry hour should leave the slot free   
IN_BUF          DB INPUT_BUF_CAP DUP(0)
IN_LEN          DB 0
TMP_ID          DW 0
TMP_PLATE       DB PLATE_SIZE DUP(' ')
TMP_TYPE        DB 0
TMP_HOUR        DB 0

; checkout time and fees for the current ticket
EXIT_HOUR       DB 0
OVERNIGHT       DB 0            ; 1 when the exit hour precedes the entry hour
HOURS           DW 0
RATE            DW 0
BASE_FEE        DW 0
SURCHARGE       DW 0
TOTAL_FEE       DW 0

; menu, prompts and error messages
CRLF            DB 13,10,'$'
LINE_EQ         DB '===========================================================',13,10,'$'
LINE_DASH       DB '-----------------------------------------------------------',13,10,'$'
MENU_HDR        DB '========================================',13,10
                DB '   8086 PARKING TICKETING & FEE SYSTEM',13,10
                DB '========================================',13,10
                DB '[1] Log Vehicle Entry (Issue Ticket)',13,10
                DB '[2] Process Vehicle Exit & Fee Checkout',13,10
                DB '[3] View Live Parking Slot Map',13,10
                DB '[4] Search Parked Vehicle by Ticket ID',13,10
                DB '[5] View Daily Parking Summary',13,10
                DB '[6] Exit Program',13,10
                DB '----------------------------------------',13,10,'$'
PR_MENU         DB 'Enter Choice: $'
PR_ID           DB 'Enter Ticket ID (1001-9999): $'
PR_PLATE        DB 'Enter Plate / Owner (1-12 chars): $'
PR_TYPE         DB 'Select Vehicle Type [1-Moto, 2-Sedan, 3-SUV]: $'
PR_ENTRY        DB 'Enter Entry Hour (0-23): $'
PR_EXIT         DB 'Enter Exit Hour (0-23): $'

ERR_MENU        DB '[ERR] Choose a number from 1 to 6.',13,10,'$'
ERR_FULL        DB '[ERR] Parking lot is full (10/10 slots occupied).',13,10,'$'
ERR_ID          DB '[ERR] Enter a 4-digit ID from 1001 to 9999.',13,10,'$'
ERR_DUP         DB '[ERR] This Ticket ID is already active.',13,10,'$'
ERR_PLATE       DB '[ERR] Enter 1-12 printable characters, not just spaces.',13,10,'$'
ERR_TYPE        DB '[ERR] Choose vehicle type 1, 2 or 3.',13,10,'$'
ERR_HOUR        DB '[ERR] Enter a whole hour from 0 to 23.',13,10,'$'
ERR_MISSING     DB '[ERR] Active Ticket ID not found.',13,10,'$'

MSG_ISSUED      DB '[OK] Ticket $'
MSG_SLOT        DB ' issued. Assigned to Slot $'
MSG_PERIOD      DB '.',13,10,'$'
MSG_PAUSE       DB 13,10,'Press any key to return to menu...$'
MSG_EXIT        DB 13,10,'Exiting Parking System. Goodbye!',13,10,'$'

; slot map and ticket search
MAP_TITLE       DB '                 LIVE PARKING LOT SLOT MAP',13,10,'$'
SEARCH_TITLE    DB '                   SEARCH PARKED VEHICLE',13,10,'$'
COL_HEADINGS    DB 'SLOT  STATUS      TICKET  PLATE/OWNER   TYPE        ENTRY',13,10,'$'
TXT_VACANT      DB '   [VACANT]    ----    ------------  ----------  --:--',13,10,'$'
TXT_OCCUPIED    DB '   [OCCUPIED]  $'
TXT_MOTO        DB 'Motorcycle$'
TXT_SEDAN       DB 'Sedan/Car $'
TXT_SUV         DB 'SUV/Van   $'
TWO_SPACES      DB '  $'
FOUR_SPACES     DB '    $'
TIME_END        DB ':00$'

; checkout and receipt
CHECKOUT_TITLE  DB '              PROCESS VEHICLE EXIT & CHECKOUT',13,10,'$'
RCPT_HDR        DB '--------------------- PARKING RECEIPT ---------------------$'
RCPT_ID         DB 13,10,'Ticket ID         ',COLON_CHAR,' $'
RCPT_PLATE      DB 13,10,'Plate / Owner     ',COLON_CHAR,' $'
RCPT_TYPE       DB 13,10,'Vehicle Type      ',COLON_CHAR,' $'
RCPT_RATE_L     DB '  ($'
RCPT_RATE_R     DB '/hr)$'
RCPT_TIME       DB 13,10,'Entry to Exit     ',COLON_CHAR,' $'
TXT_TO          DB ' to $'
TXT_NIGHT       DB '  (overnight)$'
TXT_MINIMUM     DB '  (1 hour minimum)$'
TXT_EXTENDED    DB '  (over 8 hours)$'
RCPT_HOURS      DB 13,10,'Billable Hours    ',COLON_CHAR,' $'
RCPT_BASE       DB 13,10,'Base Parking Fee  ',COLON_CHAR,' $'
TXT_TIMES       DB ' x $'
TXT_EQUALS      DB ' = $'
RCPT_EXTRA      DB 13,10,'Surcharge         ',COLON_CHAR,' $'
RCPT_TOTAL      DB 'TOTAL FEE DUE     ',COLON_CHAR,' $'
MSG_DONE        DB '[OK] Checkout complete. Slot $'
MSG_FREE        DB ' is now VACANT.',13,10,'$'

; daily summary
SUM_TITLE       DB '               DAILY PARKING SUMMARY REPORT',13,10,'$'
SUM_COUNT       DB 'Current Lot Occupancy       ',COLON_CHAR,' $'
SUM_CAPACITY    DB ' / 10 slots occupied',13,10,'$'
SUM_SERVED      DB 'Total Vehicles Served Today ',COLON_CHAR,' $'
SUM_MOTO        DB 13,10,'  - Motorcycles             ',COLON_CHAR,' $'
SUM_SEDAN       DB 13,10,'  - Sedans / Cars           ',COLON_CHAR,' $'
SUM_SUV         DB 13,10,'  - SUVs / Vans             ',COLON_CHAR,' $'
SUM_REVENUE     DB 'TOTAL DAILY REVENUE         ',COLON_CHAR,' $'

.CODE
; main menu
MAIN PROC
    MOV AX, @DATA
    MOV DS, AX
    MOV AX, 0003H               ; set the display to 80x25 text mode
    INT 10H

MENU_LOOP:
    CALL CLEAR_SCREEN
    LEA DX, MENU_HDR
    CALL PRINT_STR

MENU_RETRY:
    LEA DX, PR_MENU
    MOV BL, 1                   ; read one menu digit
    CALL READ_UINT16
    JC MENU_INVALID             ; retry unless the input was one digit
    CMP AX, 1
    JE CALL_ENTRY
    CMP AX, 2
    JE CALL_CHECKOUT
    CMP AX, 3
    JE CALL_MAP
    CMP AX, 4
    JE CALL_SEARCH
    CMP AX, 5
    JE CALL_SUMMARY
    CMP AX, 6
    JE EXIT_PROGRAM

MENU_INVALID:
    LEA DX, ERR_MENU
    CALL PRINT_STR
    JMP MENU_RETRY

CALL_ENTRY:
    CALL DO_ENTRY
    JMP MENU_RETURN

CALL_CHECKOUT:
    CALL DO_CHECKOUT
    JMP MENU_RETURN

CALL_MAP:
    CALL DO_SLOT_MAP
    JMP MENU_RETURN

CALL_SEARCH:
    CALL DO_SEARCH
    JMP MENU_RETURN

CALL_SUMMARY:
    CALL DO_SUMMARY

MENU_RETURN:
    CALL PAUSE_KEY
    JMP MENU_LOOP

EXIT_PROGRAM:
    LEA DX, MSG_EXIT
    CALL PRINT_STR
    MOV AX, 4C00H               ; exit with status 0
    INT 21H
MAIN ENDP

; 1. issue a ticket in the first free slot
; a ticket number is free to use again after checkout
DO_ENTRY PROC
    CALL PRINT_NEWLINE
    CMP OCCUPIED_SLOTS, MAX_SLOTS
    JB ENTRY_ID                 ; only ask for a ticket if there's room
ENTRY_FULL:
    LEA DX, ERR_FULL
    CALL PRINT_STR
    RET

ENTRY_ID:
    CALL READ_TICKET
    CALL FIND_TICKET
    JC ENTRY_UNIQUE             ; carry means no active ticket matched
    LEA DX, ERR_DUP
    CALL PRINT_STR
    JMP ENTRY_ID

ENTRY_UNIQUE:
    MOV TMP_ID, AX
    XOR AX, AX                  ; zero finds the first free slot
    CALL FIND_TICKET
    JC ENTRY_FULL               ; stop if the scan found no free slot

    ; si and di now point to the first free slot
    CALL READ_PLATE
ENTRY_TYPE:
    LEA DX, PR_TYPE
    MOV BL, 1
    CALL READ_UINT16
    JC ENTRY_BAD_TYPE
    CMP AX, 1
    JB ENTRY_BAD_TYPE
    CMP AX, 3
    JBE ENTRY_READ_HOUR         ; accept vehicle codes 1 through 3
ENTRY_BAD_TYPE:
    LEA DX, ERR_TYPE
    CALL PRINT_STR
    JMP ENTRY_TYPE

ENTRY_READ_HOUR:
    MOV TMP_TYPE, AL
    LEA DX, PR_ENTRY
    CALL READ_HOUR
    MOV TMP_HOUR, AL

    ; copy all 12 bytes so a shorter plate leaves no old letters behind
    CALL PLATE_OFFSET           ; bx = si * 12
    PUSH DI                     ; save the ticket offset before reusing di
    XOR DI, DI
    MOV CX, PLATE_SIZE
ENTRY_COPY:
    MOV AL, TMP_PLATE[DI]
    MOV PLATE_STRS[BX], AL
    INC DI
    INC BX
    LOOP ENTRY_COPY
    POP DI                      ; restore the offset of the ticket id

    ; count the entry here so retries never add to the totals
    MOV AL, TMP_TYPE
    MOV VEH_TYPE[SI], AL
    MOV AL, TMP_HOUR
    MOV ENTRY_HOUR[SI], AL
    MOV AX, TMP_ID
    MOV TICKET_IDS[DI], AX
    INC OCCUPIED_SLOTS
    INC VEHICLES_SERVED
    CALL TYPE_OFFSET
    INC TYPE_COUNT[BX]

    LEA DX, MSG_ISSUED
    CALL PRINT_STR
    MOV AX, TICKET_IDS[DI]
    CALL PRINT_UINT16
    LEA DX, MSG_SLOT
    CALL PRINT_STR
    MOV AX, SI
    INC AX                      ; show slot 1 for index 0
    CALL PRINT_UINT16
    LEA DX, MSG_PERIOD
    CALL PRINT_STR
    RET
DO_ENTRY ENDP

; 2. check out a vehicle
; print the receipt while the ticket number is still in the slot
DO_CHECKOUT PROC
    LEA DX, CHECKOUT_TITLE
    CALL SHOW_TITLE
    CALL LOOKUP
    JC CHECKOUT_DONE            ; skip billing if the ticket is missing

    LEA DX, PR_EXIT
    CALL READ_HOUR
    MOV EXIT_HOUR, AL
    CALL CALCULATE_FEE
    CALL PRINT_RECEIPT

    MOV AX, TOTAL_FEE
    ADD TOTAL_REVENUE, AX
    ADC REVENUE_HI, 0           ; add the carry when the low word wraps
    MOV TICKET_IDS[DI], 0       ; zero makes this slot available again
    DEC OCCUPIED_SLOTS          ; the daily entry counts stay the same

    LEA DX, MSG_DONE
    CALL PRINT_STR
    MOV AX, SI
    INC AX
    CALL PRINT_UINT16
    LEA DX, MSG_FREE
    CALL PRINT_STR
CHECKOUT_DONE:
    RET
DO_CHECKOUT ENDP

; si selects the parked vehicle. the exit hour is already in range.
; save the hours, rate, base fee, surcharge and total for the receipt
CALCULATE_FEE PROC
    XOR AX, AX
    MOV AL, EXIT_HOUR
    XOR BX, BX
    MOV BL, ENTRY_HOUR[SI]      ; ax holds the exit hour, bx the entry hour
    MOV OVERNIGHT, 0
    MOV SURCHARGE, 0            ; start each checkout with no extra fee

    ; an earlier exit means the driver stayed past midnight
    CMP AX, BX
    JAE FEE_SUBTRACT            ; same day, including equal hours
    ADD AX, HOURS_PER_DAY       ; 22 to 04 takes 28 - 22 = 6 hours
    MOV OVERNIGHT, 1
FEE_SUBTRACT:
    SUB AX, BX
    JNZ FEE_DURATION_OK
    INC AX                      ; bill one hour if the times match
FEE_DURATION_OK:
    MOV HOURS, AX

    ; a stay from 23 to 00 costs 150 extra even though it lasts one hour
    CMP OVERNIGHT, 1
    JE FEE_EXTRA                ; both rules lead to the same flat fee
    CMP AX, NORMAL_HOURS
    JBE FEE_RATE                ; up to 8 hours on the same day is exempt
FEE_EXTRA:
    MOV SURCHARGE, EXTRA_FEE

FEE_RATE:
    CALL TYPE_OFFSET            ; bx = (type - 1) * 2
    MOV AX, HOURLY_RATES[BX]
    MOV RATE, AX
    MUL HOURS                   ; the largest base fee is 80 * 23 = 1840
    MOV BASE_FEE, AX
    ADD AX, SURCHARGE           ; the largest total fits in ax (1990)
    MOV TOTAL_FEE, AX
    RET
CALCULATE_FEE ENDP

; keep di for clearing the ticket and si for printing the slot number
; ax, bx, cx and dx are temporary here
PRINT_RECEIPT PROC
    LEA DX, RCPT_HDR
    CALL PRINT_STR
    LEA DX, RCPT_ID
    CALL PRINT_STR
    MOV AX, TICKET_IDS[DI]
    CALL PRINT_UINT16
    LEA DX, RCPT_PLATE
    CALL PRINT_STR
    CALL PRINT_PLATE
    LEA DX, RCPT_TYPE
    CALL PRINT_STR
    CALL PRINT_TYPE
    LEA DX, RCPT_RATE_L
    CALL PRINT_STR
    MOV AX, RATE
    CALL PRINT_UINT16
    LEA DX, RCPT_RATE_R
    CALL PRINT_STR

    LEA DX, RCPT_TIME
    CALL PRINT_STR
    MOV AL, ENTRY_HOUR[SI]
    CALL PRINT_TIME
    LEA DX, TXT_TO
    CALL PRINT_STR
    MOV AL, EXIT_HOUR
    CALL PRINT_TIME
    LEA DX, RCPT_HOURS
    CALL PRINT_STR
    MOV AX, HOURS
    CALL PRINT_UINT16
    MOV AL, EXIT_HOUR
    CMP AL, ENTRY_HOUR[SI]
    JNE RECEIPT_BASE            ; only show the minimum for matching hours
    LEA DX, TXT_MINIMUM
    CALL PRINT_STR

RECEIPT_BASE:
    LEA DX, RCPT_BASE
    CALL PRINT_STR
    MOV AX, HOURS
    CALL PRINT_UINT16
    LEA DX, TXT_TIMES
    CALL PRINT_STR
    MOV AX, RATE
    CALL PRINT_UINT16
    LEA DX, TXT_EQUALS
    CALL PRINT_STR
    MOV AX, BASE_FEE
    CALL PRINT_UINT16

    LEA DX, RCPT_EXTRA
    CALL PRINT_STR
    MOV AX, SURCHARGE
    CALL PRINT_UINT16
    CMP SURCHARGE, 0
    JE RECEIPT_TOTAL            ; skip the reason if the surcharge is zero
    LEA DX, TXT_NIGHT
    CMP OVERNIGHT, 1
    JE RECEIPT_REASON           ; overnight takes priority if both apply
    LEA DX, TXT_EXTENDED
RECEIPT_REASON:
    CALL PRINT_STR

RECEIPT_TOTAL:
    CALL PRINT_NEWLINE
    LEA DX, LINE_DASH
    CALL PRINT_STR
    LEA DX, RCPT_TOTAL
    CALL PRINT_STR
    MOV AX, TOTAL_FEE
    CALL PRINT_UINT16
    CALL PRINT_NEWLINE
    LEA DX, LINE_EQ
    CALL PRINT_STR
    RET
PRINT_RECEIPT ENDP

; 3. show all ten slots, including gaps between parked vehicles
DO_SLOT_MAP PROC
    LEA DX, MAP_TITLE
    CALL SHOW_TITLE
    CALL PRINT_COLUMNS
    XOR SI, SI
    XOR DI, DI
MAP_LOOP:
    CALL PRINT_SLOT
    INC SI                      ; type and hour use one byte per slot
    ADD DI, 2                   ; ticket numbers use two bytes per slot
    CMP SI, MAX_SLOTS
    JB MAP_LOOP                 ; stop after slot 10

    LEA DX, LINE_EQ
    CALL PRINT_STR
    CALL PRINT_OCCUPANCY
    RET
DO_SLOT_MAP ENDP

; 4. show the ticket and leave the vehicle parked
DO_SEARCH PROC
    LEA DX, SEARCH_TITLE
    CALL SHOW_TITLE
    CALL LOOKUP
    RET
DO_SEARCH ENDP

; 5. show occupancy, entries by type and fees collected so far
; count vehicles on entry and payments at checkout
DO_SUMMARY PROC
    LEA DX, SUM_TITLE
    CALL SHOW_TITLE
    CALL PRINT_OCCUPANCY
    LEA DX, SUM_SERVED
    CALL PRINT_STR
    MOV AX, VEHICLES_SERVED
    CALL PRINT_UINT16

    LEA DX, SUM_MOTO
    CALL PRINT_STR
    MOV AX, TYPE_COUNT[0]
    CALL PRINT_UINT16
    LEA DX, SUM_SEDAN
    CALL PRINT_STR
    MOV AX, TYPE_COUNT[2]
    CALL PRINT_UINT16
    LEA DX, SUM_SUV
    CALL PRINT_STR
    MOV AX, TYPE_COUNT[4]
    CALL PRINT_UINT16

    CALL PRINT_NEWLINE
    LEA DX, LINE_DASH
    CALL PRINT_STR
    LEA DX, SUM_REVENUE
    CALL PRINT_STR
    MOV AX, TOTAL_REVENUE
    MOV DX, REVENUE_HI
    CALL PRINT_UINT32           ; print both words as one amount
    CALL PRINT_NEWLINE
    LEA DX, LINE_EQ
    CALL PRINT_STR
    RET
DO_SUMMARY ENDP

; ticket lookup and display

; search for the id in ax, or pass zero to find the first free slot
; on a match, carry is clear. si is the slot index and di = si * 2.
; a miss sets carry. ax still holds the original id either way.
FIND_TICKET PROC
    XOR SI, SI
    XOR DI, DI
FIND_NEXT:
    CMP TICKET_IDS[DI], AX
    JE FIND_MATCH               ; stop at the first match
    INC SI
    ADD DI, 2
    CMP SI, MAX_SLOTS
    JB FIND_NEXT                ; try the next slot while si is below 10
    STC
    RET
FIND_MATCH:
    CLC
    RET
FIND_TICKET ENDP

; search and checkout share the same prompt and ticket display
; set the carry flag after printing. a missing ticket sets it to 1.
LOOKUP PROC
    CALL READ_TICKET
    CALL FIND_TICKET
    JC LOOKUP_MISSING
    CALL PRINT_NEWLINE
    CALL PRINT_COLUMNS
    CALL PRINT_SLOT
    CLC
    RET
LOOKUP_MISSING:
    LEA DX, ERR_MISSING
    CALL PRINT_STR
    STC
    RET
LOOKUP ENDP

; rates and counts are words, so types 1, 2 and 3 use byte offsets 0, 2 and 4
TYPE_OFFSET PROC
    XOR BX, BX
    MOV BL, VEH_TYPE[SI]
    DEC BX
    ADD BX, BX
    RET
TYPE_OFFSET ENDP

; bx = si * 12, so the last plate uses bytes 108 through 119
PLATE_OFFSET PROC
    MOV AX, PLATE_SIZE
    MUL SI
    MOV BX, AX
    RET
PLATE_OFFSET ENDP

PRINT_COLUMNS PROC
    LEA DX, COL_HEADINGS
    CALL PRINT_STR
    LEA DX, LINE_DASH
    CALL PRINT_STR
    RET
PRINT_COLUMNS ENDP

; keep si and di on the same slot after printing a row
PRINT_SLOT PROC
    MOV DL, ' '
    CALL PRINT_CHAR
    MOV AX, SI
    INC AX
    CALL PRINT_TWO
    CMP TICKET_IDS[DI], 0
    JNE SLOT_ACTIVE
    LEA DX, TXT_VACANT          ; a vacant slot may still hold an old plate
    CALL PRINT_STR
    RET
SLOT_ACTIVE:
    LEA DX, TXT_OCCUPIED
    CALL PRINT_STR
    MOV AX, TICKET_IDS[DI]
    CALL PRINT_UINT16
    LEA DX, FOUR_SPACES
    CALL PRINT_STR
    CALL PRINT_PLATE
    LEA DX, TWO_SPACES
    CALL PRINT_STR
    CALL PRINT_TYPE
    LEA DX, TWO_SPACES
    CALL PRINT_STR
    MOV AL, ENTRY_HOUR[SI]
    CALL PRINT_TIME
    CALL PRINT_NEWLINE
    RET
PRINT_SLOT ENDP

; each type takes ten columns so the entry times line up
PRINT_TYPE PROC
    LEA DX, TXT_MOTO
    CMP VEH_TYPE[SI], 1
    JE TYPE_READY
    LEA DX, TXT_SEDAN
    CMP VEH_TYPE[SI], 2
    JE TYPE_READY
    LEA DX, TXT_SUV
TYPE_READY:
    CALL PRINT_STR
    RET
PRINT_TYPE ENDP

; print one character at a time so a '$' in a plate won't cut it short
PRINT_PLATE PROC
    CALL PLATE_OFFSET
    MOV CX, PLATE_SIZE
PLATE_LOOP:
    MOV DL, PLATE_STRS[BX]
    CALL PRINT_CHAR
    INC BX
    LOOP PLATE_LOOP
    RET
PRINT_PLATE ENDP

PRINT_OCCUPANCY PROC
    LEA DX, SUM_COUNT
    CALL PRINT_STR
    MOV AX, OCCUPIED_SLOTS
    CALL PRINT_UINT16
    LEA DX, SUM_CAPACITY
    CALL PRINT_STR
    RET
PRINT_OCCUPANCY ENDP

; keyboard input and validation

; a valid ticket has four digits and falls between 1001 and 9999
READ_TICKET PROC
ID_RETRY:
    LEA DX, PR_ID
    MOV BL, 4
    CALL READ_UINT16
    JC ID_INVALID
    CMP AX, MIN_ID
    JB ID_INVALID
    CMP AX, MAX_ID
    JBE ID_VALID
ID_INVALID:
    LEA DX, ERR_ID
    CALL PRINT_STR
    JMP ID_RETRY
ID_VALID:
    RET
READ_TICKET ENDP

; dx points to the entry or exit prompt. the hour comes back in ax.
READ_HOUR PROC
HOUR_RETRY:
    MOV BL, 2                   ; accept both 9 and 09
    CALL READ_UINT16
    JC HOUR_INVALID
    CMP AX, MAX_HOUR
    JBE HOUR_VALID
HOUR_INVALID:
    PUSH DX                     ; reuse the same prompt on a retry
    LEA DX, ERR_HOUR
    CALL PRINT_STR
    POP DX
    JMP HOUR_RETRY
HOUR_VALID:
    RET
READ_HOUR ENDP

; read up to 12 characters for the plate or owner's name
; si and di already point to the free slot, so leave them alone
READ_PLATE PROC
PLATE_RETRY:
    LEA DX, PR_PLATE
    CALL PRINT_STR
    CALL READ_LINE
    XOR CX, CX
    MOV CL, IN_LEN
    JCXZ PLATE_INVALID
    CMP CL, PLATE_SIZE
    JA PLATE_INVALID            ; reject a long plate before copying it

    XOR BX, BX
    XOR DL, DL                  ; dl tracks whether we found a non-space
PLATE_CHECK:
    MOV AL, IN_BUF[BX]
    CMP AL, ' '
    JE PLATE_NEXT
    MOV DL, 1
PLATE_NEXT:
    MOV TMP_PLATE[BX], AL
    INC BX
    LOOP PLATE_CHECK
    CMP DL, 0
    JNE PLATE_PAD               ; pad the plate if it has a non-space
PLATE_INVALID:
    LEA DX, ERR_PLATE
    CALL PRINT_STR
    JMP PLATE_RETRY

PLATE_PAD:
    CMP BX, PLATE_SIZE
    JAE PLATE_VALID
    MOV TMP_PLATE[BX], ' '      ; fill the rest of the field with spaces
    INC BX
    JMP PLATE_PAD
PLATE_VALID:
    RET
READ_PLATE ENDP

; ds:dx points to the prompt. bl limits the input to 1, 2 or 4 digits.
; on success, ax holds the number and carry is clear. a bad line sets carry.
; even the largest four-digit value, 9999, fits in ax
READ_UINT16 PROC
    PUSH BX
    PUSH CX
    PUSH DX
    PUSH SI
    CALL PRINT_STR
    CALL READ_LINE
    XOR CX, CX
    MOV CL, IN_LEN
    JCXZ NUM_ERROR              ; an empty line isn't zero
    CMP CL, BL
    JA NUM_ERROR                ; check the length before doing any math

    XOR AX, AX
    XOR SI, SI
    MOV BX, 10
NUM_DIGIT:
    CMP IN_BUF[SI], '0'
    JB NUM_ERROR
    CMP IN_BUF[SI], '9'
    JA NUM_ERROR
    MUL BX                      ; the product fits in ax, leaving dx zero
    MOV DL, IN_BUF[SI]
    SUB DL, '0'
    ADD AX, DX                  ; ax = previous value * 10 + new digit
    INC SI
    LOOP NUM_DIGIT
    CLC
    JMP NUM_DONE
NUM_ERROR:
    STC
NUM_DONE:
    POP SI                      ; pop and ret leave carry unchanged
    POP DX
    POP CX
    POP BX
    RET
READ_UINT16 ENDP

; read printable characters until enter. in_len counts the bytes saved.
; we need a 13th byte to tell a full plate from one that is too long
READ_LINE PROC
    PUSH AX
    PUSH BX
    PUSH DX
    XOR BX, BX
LINE_READ:
    MOV AH, 08H                 ; handle echo and backspace ourselves
    INT 21H
    CMP AL, 0DH
    JE LINE_ENTER
    CMP AL, 08H
    JE LINE_BACK
    CMP AL, 00H
    JE LINE_EXTENDED            ; a zero starts an extended key
    CMP AL, 20H
    JB LINE_READ
    CMP AL, 7EH
    JA LINE_READ
    CMP BX, INPUT_BUF_CAP
    JAE LINE_READ               ; still allow backspace when full
    MOV IN_BUF[BX], AL
    INC BX
    MOV DL, AL
    CALL PRINT_CHAR
    JMP LINE_READ

LINE_EXTENDED:
    MOV AH, 08H                 ; discard the second byte of the key
    INT 21H
    JMP LINE_READ

LINE_BACK:
    CMP BX, 0
    JE LINE_READ                ; nothing left to erase
    DEC BX
    MOV DL, 08H                 ; move left, blank the cell, then move left
    CALL PRINT_CHAR
    MOV DL, ' '
    CALL PRINT_CHAR
    MOV DL, 08H
    CALL PRINT_CHAR
    JMP LINE_READ

LINE_ENTER:
    MOV IN_LEN, BL
    CALL PRINT_NEWLINE
    POP DX
    POP BX
    POP AX
    RET
READ_LINE ENDP

; screen and number output

; clear all 25 rows and move the cursor to the upper left
CLEAR_SCREEN PROC
    PUSH AX
    PUSH BX
    PUSH CX
    PUSH DX
    MOV AX, 0600H               ; scrolling by zero clears the window
    MOV BH, 07H                 ; light gray on black
    XOR CX, CX                  ; top left at row 0, column 0
    MOV DX, 184FH               ; bottom right at row 24, column 79
    INT 10H
    MOV AH, 02H                 ; move the cursor on page 0
    XOR BH, BH
    XOR DX, DX
    INT 10H
    POP DX
    POP CX
    POP BX
    POP AX
    RET
CLEAR_SCREEN ENDP

; ds:dx points to the heading between the two lines
SHOW_TITLE PROC
    CALL CLEAR_SCREEN
    PUSH DX
    LEA DX, LINE_EQ
    CALL PRINT_STR
    POP DX
    CALL PRINT_STR
    LEA DX, LINE_EQ
    CALL PRINT_STR
    RET
SHOW_TITLE ENDP

; print the string at ds:dx up to the first '$'
PRINT_STR PROC
    PUSH AX
    MOV AH, 09H
    INT 21H
    POP AX
    RET
PRINT_STR ENDP

; dl holds the character to print
PRINT_CHAR PROC
    PUSH AX
    MOV AH, 02H
    INT 21H
    POP AX
    RET
PRINT_CHAR ENDP

PRINT_NEWLINE PROC
    PUSH DX
    LEA DX, CRLF
    CALL PRINT_STR
    POP DX
    RET
PRINT_NEWLINE ENDP

; al holds the hour. append ':00' since we only record whole hours.
PRINT_TIME PROC
    CALL PRINT_TWO
    LEA DX, TIME_END
    CALL PRINT_STR
    RET
PRINT_TIME ENDP

; keep the leading zero on single-digit hours and slot numbers
PRINT_TWO PROC
    PUSH AX
    PUSH DX
    AAM                         ; ah gets the tens, al gets the ones
    ADD AX, 3030H               ; turn both digits into ASCII characters
    MOV DL, AH
    CALL PRINT_CHAR
    MOV DL, AL
    CALL PRINT_CHAR
    POP DX
    POP AX
    RET
PRINT_TWO ENDP

; clear dx so the same routine can print a 16-bit value from ax
PRINT_UINT16 PROC
    PUSH DX
    XOR DX, DX
    CALL PRINT_UINT32
    POP DX
    RET
PRINT_UINT16 ENDP

; print the unsigned value in dx:ax using two divisions per digit
; first divide the high word by 10. the remainder in dx is at most 9.
; that keeps the next quotient in range even if the low word is 65535.
PRINT_UINT32 PROC
    PUSH AX
    PUSH BX
    PUSH CX
    PUSH DX
    PUSH DI
    MOV BX, 10
    XOR CX, CX
NUM_DIVIDE:
    PUSH AX                     ; save the low word for the second division
    MOV AX, DX
    XOR DX, DX
    DIV BX
    MOV DI, AX                  ; save the high half of the quotient
    POP AX
    DIV BX                      ; dx now holds the rightmost decimal digit
    PUSH DX
    INC CX
    MOV DX, DI
    CMP DX, 0
    JNE NUM_DIVIDE              ; keep going while either word is nonzero
    CMP AX, 0
    JNE NUM_DIVIDE
NUM_PRINT:
    POP DX                      ; the last digit saved is the first to print
    ADD DL, '0'
    CALL PRINT_CHAR
    LOOP NUM_PRINT
    POP DI
    POP DX
    POP CX
    POP BX
    POP AX
    RET
PRINT_UINT32 ENDP

; wait for one key before redrawing the menu
PAUSE_KEY PROC
    LEA DX, MSG_PAUSE
    CALL PRINT_STR
    MOV AH, 08H
    INT 21H
    CMP AL, 0
    JNE PAUSE_DONE
    MOV AH, 08H                 ; skip the scan code after a zero prefix
    INT 21H
PAUSE_DONE:
    RET
PAUSE_KEY ENDP

END MAIN
