{ Safe Altium script test V2 for LA_SERVO_V1.0.
  This script does not modify the PCB.

  Run procedure RunMe.
  If Altium only shows Main, run Main instead.
}

procedure RunMe;
var
    Board : IPCB_Board;
    Msg   : String;
begin
    Board := PCBServer.GetCurrentPCBBoard;

    if Board = nil then
    begin
        ShowMessage(
            'No active PCB board was found.' + #13#10 + #13#10 +
            'Please do this:' + #13#10 +
            '1. Click the LA_SERVO_V1.0.PcbDoc tab at the top.' + #13#10 +
            '2. Make sure the board graphics are visible.' + #13#10 +
            '3. Return to this script tab.' + #13#10 +
            '4. Run RunMe again.'
        );
        exit;
    end;

    Msg := 'Safe test passed.' + #13#10 + #13#10 +
           'Codex script can access the active PCB board.' + #13#10 +
           'Next step can create net classes/rules or test vias.';
    ShowMessage(Msg);
end;

procedure Main;
begin
    RunMe;
end;
