Set the selected altitude.<br />

Set selected altitude value:<br />
`Coherent.call("AP_ALT_VAR_SET_ENGLISH", 1, Simplane.getAutoPilotDisplayedAltitudeLockValue(), forceNextAltitudeUpdateBool);`

Enable selected altitude mode:<br />
`SimVar.SetSimVarValue("K:ALTITUDE_SLOT_INDEX_SET", "number", 1);`