This is a list of procedures that experience strange issues (not known issues e.g. non-implemented legs or transitions!), or have a good sequence of legs to prove certain aspects of the LNAV code (including stuff not implemented yet).

Proc | Notes
-----| -----
EGLL ILS 27R | CR -> CI
MHTG RNAV 02 | Weird issue with TG015 arc... double waypoint?
OJAQ ILS 01 | Complex VOR - PI - ILS approach
TNCB VORZ10 via CF10 | HF-CF
EGKK 26L LAM6M | Forced turn
LOWI 08 KOGO3J, OBED3J, RTT3J, or UNKE2J | Forced turn into HA
LSZH ILS16 via KLO | Nice HF example
NZHN ILS18L via YOGIT | Nice HF example
LOWL ILS 26 via LNZ | Nice HF-CF example
SKRG ILS ILS01-Z via RNG | Nice HF-CF example
GARM24 - EDNY ILS24 | Good example of approach the needs legs deleted to string it with the STAR
RJAA SUNNS2 SID 16R | MS/Navblue data starts with an FD leg that isn't handled well
SBFZ EDVA1A SID 13 | CI -> IF -> TF sequence which geom stringing doesn't handle properly
EDDF TAU2Q SID 23L | CI -> FA sequence isn't handled well
LZIB TOVKA1A SID 31 | 329 degree forced transition from CA -> CI. CI leg sequences before the course capture transition has a chance
LPAZ ETROX4S SID 18 | Funky sequence that trips up intercept logic