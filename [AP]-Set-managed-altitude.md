Set the managed altitude target.<br />

Set managed altitude target:<br />
`Coherent.call("AP_ALT_VAR_SET_ENGLISH", 1, Simplane.getAutoPilotDisplayedAltitudeLockValue(), this._forceNextAltitudeUpdate);`  
`Coherent.call("AP_ALT_VAR_SET_ENGLISH", 2, Simplane.getAutoPilotDisplayedAltitudeLockValue(), this._forceNextAltitudeUpdate);`

Set to managed altitude mode:<br />
`SimVar.SetSimVarValue("K:ALTITUDE_SLOT_INDEX_SET", "number", 2);`