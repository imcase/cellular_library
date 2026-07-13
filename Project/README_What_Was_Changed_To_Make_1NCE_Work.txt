## main.tbs:
line 12: const CELL__CARRIER_ID=""
line 26: cell__start(CELL__SIMCARD_PIN, CELL__AT_APN, CELL__CARRIER_ID, CELL__MYUSERNAME, CELL__MYPASSWORD)

## cell.tbh:
line 314: const CELL__CGREG_0_1 = "CGREG: 0,1"
line 315: const CELL__CGREG_0_5 = "CGREG: 0,5"
line 316: const CELL__CGREG_1_5 = "CGREG: 1,5"
line 424: #define CELL__AT_CARRIER_INPUT ( CELL__AT_PLUS + "COPS" + "=" + "1,2," + CELL__QUOTMARK + cell__carrierid + CELL__QUOTMARK )
line 802: PHASE_AT_CARRIER,
line 1314: declare function cell__start(byref pin as string(CELL__16b_LEN), byref apn as string, byref carrierid as string,

## cell.tbs:
line 94: dim cell__carrierid as string(CELL__16b_LEN)

line 205 to 210:
#ifndef CELL__AT_REPLIED_WITH_CGREG_0_5
    #define CELL__AT_REPLIED_WITH_CGREG_0_5 ( INSTR(1, cell__reply, CELL__CGREG_0_5, 1) <> 0 )
#endif
#ifndef CELL__AT_REPLIED_WITH_CGREG_1_5
    #define CELL__AT_REPLIED_WITH_CGREG_1_5 ( INSTR(1, cell__reply, CELL__CGREG_1_5, 1) <> 0 )
#endif

line 313: function cell__start(byref pin as string(CELL__16b_LEN), byref apn as string, byref carrierid as string,
line 393: cell__carrierid = CELL__EMPTYSTRING

line 2097 to 2099:
			if NOT CELL__AT_REPLIED_WITH_CGREG_0_1 and 
				NOT CELL__AT_REPLIED_WITH_CGREG_1_5 and 
					NOT CELL__AT_REPLIED_WITH_CGREG_0_5 then	'match was NOT found
					
line 4691: cell__start(cell__pin, cell__apn, cell__carrierid, cell__username, cell__password)	'restart and initialize modem
line 4873: PHASE_PWR_DONOT_CHANGE, PHASE_AT_CARRIER,
line 4879: PHASE_PWR_DONOT_CHANGE, PHASE_AT_CARRIER,
line 4889 to 4897:
		case PHASE_AT_CARRIER:
			if NOT (cell__carrierid = CELL__EMPTYSTRING) then
				cell__at_cmd_exec(CELL__AT_CARRIER_INPUT,
									PHASE_PWR_DONOT_CHANGE, PHASE_AT_COPS,
										PHASE_PPP_DONOT_CHANGE, PHASE_GPS_DONOT_CHANGE,
											PHASE_PARSE_AT_MESSAGE)		
			else
				cell__op_at_phase = PHASE_AT_COPS
			end if	