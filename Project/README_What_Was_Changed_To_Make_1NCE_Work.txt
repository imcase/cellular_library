## main.tbs:
line 12: const CELL__CARRIER_ID=""
line 26: cell__start(CELL__SIMCARD_PIN, CELL__AT_APN, CELL__CARRIER_ID, CELL__MYUSERNAME, CELL__MYPASSWORD)

## cell.tbh:
line 314: const CELL__CGREG_COLON = "CGREG:"
line 315: const CELL__CGREG_COMMA_1 = ",1"
line 316: const CELL__CGREG_COMMA_5 = ",5"
line 424: #define CELL__AT_CARRIER_INPUT ( CELL__AT_PLUS + "COPS" + "=" + "1,2," + CELL__QUOTMARK + cell__carrierid + CELL__QUOTMARK )
line 803: PHASE_AT_CARRIER,
line 1315: declare function cell__start(byref pin as string(CELL__16b_LEN), byref apn as string, byref carrierid as string,

## cell.tbs:
line 94: dim cell__carrierid as string(CELL__16b_LEN)

line 202 to 210:
#ifndef CELL__AT_REPLIED_WITH_CGREG_COLON
    #define CELL__AT_REPLIED_WITH_CGREG_COLON ( INSTR(1, cell__reply, CELL__CGREG_COLON, 1) <> 0 )
#endif
#ifndef CELL__AT_REPLIED_WITH_CGREG_COMMA_1
    #define CELL__AT_REPLIED_WITH_CGREG_COMMA_1 ( INSTR(7, cell__reply, CELL__CGREG_COMMA_1, 1) <> 0 )
#endif
#ifndef CELL__AT_REPLIED_WITH_CGREG_COMMA_5
    #define CELL__AT_REPLIED_WITH_CGREG_COMMA_5 ( INSTR(7, cell__reply, CELL__CGREG_COMMA_5, 1) <> 0 )
#endif

line 316 to 317: 
function cell__start(byref pin as string(CELL__16b_LEN), byref apn as string, byref carrierid as string,
						byref username as string, byref password as string) as en_cell__status_phases

line 320: cell__carrierid = carrierid

line 396: cell__carrierid = CELL__EMPTYSTRING

line 2100 to 2111:
			if CELL__AT_REPLIED_WITH_CGREG_COLON and NOT (CELL__AT_REPLIED_WITH_CGREG_COMMA_1 or 
					CELL__AT_REPLIED_WITH_CGREG_COMMA_5) then	'match was NOT found

				'Retry executing & parsing AT+CGREG? for a specified number of times...
				'... by running `cell__at_parse_message_retry`
				cell__at_parse_message_retry(next_pwr_phase, next_at_phase, next_ppp_phase, next_gps_phase, PHASE_PARSE_IDLE)
			else	'match was found
				'In case `CGREG: 0,1` has been replied, then set boolean to back to FALSE
				if (cell__at_cgreg_dblchk_isEnabled = TRUE) then
					cell__at_cgreg_dblchk_isEnabled = FALSE	'reset boolean
				end if
			end if
					
line 4694: cell__start(cell__pin, cell__apn, cell__carrierid, cell__username, cell__password)	'restart and initialize modem
line 4874 to 4884:
		case PHASE_AT_CPIN_CHECK:
			cell__at_cmd_exec(CELL__AT_CPIN_Q,
								PHASE_PWR_DONOT_CHANGE, PHASE_AT_CARRIER,
									PHASE_PPP_DONOT_CHANGE, PHASE_GPS_DONOT_CHANGE,
										PHASE_PARSE_AT_MESSAGE)

		case PHASE_AT_CPIN:
			cell__at_cmd_exec(CELL__AT_CPIN,
								PHASE_PWR_DONOT_CHANGE, PHASE_AT_CARRIER,
									PHASE_PPP_DONOT_CHANGE, PHASE_GPS_DONOT_CHANGE,
										PHASE_PARSE_AT_MESSAGE)
line 4892 to 4900:
		case PHASE_AT_CARRIER:
			if NOT (cell__carrierid = CELL__EMPTYSTRING) then
				cell__at_cmd_exec(CELL__AT_CARRIER_INPUT,
									PHASE_PWR_DONOT_CHANGE, PHASE_AT_COPS,
										PHASE_PPP_DONOT_CHANGE, PHASE_GPS_DONOT_CHANGE,
											PHASE_PARSE_AT_MESSAGE)		
			else
				cell__op_at_phase = PHASE_AT_COPS
			end if	