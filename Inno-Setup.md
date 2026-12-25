# Using ytool in an Inno Setup installer

Needs **ytool 0.9.9ag** or later and **Inno Setup 7**; no extra DLL. The installer below:

- asks ytool how much room the game needs, and checks the disk;
- shows a real progress bar;
- can be cancelled while it unpacks: ytool deletes what it wrote;
- installs nothing, and shows ytool's message, when the `.ytp` is damaged or the disk is full.

## What ytool gives you

| You need | Use |
|---|---|
| Size of the game, before unpacking | `ytool info game.ytp` on stdout: `size=`, `files=`, `packed=`, `type=`... |
| Progress | `decode -bar`: lines `BYTES <written> <total> <read> <.ytp size>` on stderr |
| Cancel | `decode -cancel:<name>`, then set the event `Local\ytool-cancel-<name>` |
| Result | exit code: 0 = done, 130 = cancelled, anything else = error (its message is the last line) |

`total` is 0, and `size=` is `unknown`, for a `.ytp` made before 0.9.9ag or from stdin: use the share
read of the `.ytp` then, as the example does.

## Files

```
ytool precomp -mzlib+preflate -d1 -zsp2 "C:\Games\My Game" game.ytp
```

Put `game.iss` and `ytool.exe` (the full build, one file) in a folder and compile. `game.ytp` goes next to
the `setup.exe` that Inno makes. For a `.ytp` in parts (`-chunk4gb`), set `Archive` to `game.ytp.001`; ytool
finds the others.

## game.iss

```pascal
; Inno Setup 7 + ytool 0.9.9ag: unpacks game.ytp, next to the setup, into {app}
#define Archive "game.ytp"
#define GameName "My Game"
#define GameExe "Game.exe"

[Setup]
AppName={#GameName}
AppVersion=1.0
DefaultDirName={autopf}\{#GameName}
DefaultGroupName={#GameName}
OutputBaseFilename=setup
DisableDirPage=no

[Files]
; ytool.exe, inside the setup; taken out to {tmp} by the code below
Source: "ytool.exe"; Flags: dontcopy

[Icons]
Name: "{group}\{#GameName}"; Filename: "{app}\{#GameExe}"

[UninstallDelete]
; what ytool wrote is not in Inno's list
Type: filesandordirs; Name: "{app}"

[Code]
var
  Running, Unpacked, CancelAsked, Closing, Closed: Boolean;
  CancelEvent: NativeUInt;
  Size: Int64;          // bytes once unpacked, -1 = the .ytp does not say
  LastText: String;     // what ytool said last: its error, when it fails

function CreateEvent(Attr: NativeUInt; Manual, Initial: BOOL; Name: String): NativeUInt;
  external 'CreateEventW@kernel32.dll stdcall';
function SetEvent(H: NativeUInt): BOOL;
  external 'SetEvent@kernel32.dll stdcall';
function CloseHandle(H: NativeUInt): BOOL;
  external 'CloseHandle@kernel32.dll stdcall';
function EnableWindow(Wnd: HWND; Enable: BOOL): BOOL;
  external 'EnableWindow@user32.dll stdcall';

// 1. How much room the game needs: "ytool info" prints name=value lines
function InitializeSetup: Boolean;
var
  Code, I: Integer;
  Output: TExecOutput;
begin
  Size := -1;
  ExtractTemporaryFile('ytool.exe');
  if ExecAndCaptureOutput(ExpandConstant('{tmp}\ytool.exe'),
    ExpandConstant('info "{src}\{#Archive}"'), '', SW_SHOWNORMAL,
    ewWaitUntilTerminated, Code, Output) and (Code = 0) then
    for I := 0 to GetArrayLength(Output.StdOut) - 1 do
      if Pos('size=', Output.StdOut[I]) = 1 then
        Size := StrToInt64Def(Trim(Copy(Output.StdOut[I], 6, 30)), -1);
  Result := Code = 0;
  if not Result then
    SuppressibleMsgBox('{#Archive} is missing or damaged.', mbError, MB_OK, IDOK);
end;

function NextButtonClick(CurPageID: Integer): Boolean;
var
  Free, Total: Int64;
begin
  Result := True;
  // (64 MB more, for what Inno itself installs)
  if (CurPageID = wpSelectDir) and (Size > 0) and GetSpaceOnDisk64(
    AddBackslash(ExtractFileDrive(WizardDirValue)), Free, Total) and (Free < Size + 67108864) then
    Result := SuppressibleMsgBox('The game needs ' + IntToStr(Size div 1048576) + ' MB and there are ' +
      IntToStr(Free div 1048576) + ' MB free. Go on?', mbError, MB_YESNO, IDNO) = IDYES;
end;

// Word number N (from 1) of a line, as a number
function Num(Line: String; N: Integer): Int64;
begin
  while N > 1 do
  begin
    Delete(Line, 1, Pos(' ', Line));
    N := N - 1;
  end;
  if Pos(' ', Line) > 0 then
    Line := Copy(Line, 1, Pos(' ', Line) - 1);
  Result := StrToInt64Def(Line, 0);
end;

// 2. Every line ytool prints. "BYTES written total read total" moves the bar
procedure YtoolLine(const S: String; const Error, FirstLine: Boolean);
var
  Done, Total: Int64;
begin
  // Inno turns the window off while a program runs: back on, for Cancel
  if FirstLine then
    EnableWindow(WizardForm.Handle, True);
  if Error or (Trim(S) = '') or (Pos('PROGRESS ', S) = 1) or (Pos('STAGE ', S) = 1) then
    Exit;
  if Pos('BYTES ', S) <> 1 then
  begin
    LastText := S;
    Exit;
  end;
  Done := Num(S, 2);
  Total := Num(S, 3);
  if Total = 0 then  // a .ytp from before 0.9.9ag: the share read so far
  begin
    Done := Num(S, 4);
    Total := Num(S, 5);
  end;
  if Total > 0 then
  begin
    WizardForm.ProgressGauge.Max := 1000;
    WizardForm.ProgressGauge.Position := (Done * 1000) div Total;
    if not CancelAsked then
      WizardForm.StatusLabel.Caption := 'Unpacking... ' + IntToStr((Done * 100) div Total) +
        '% (' + IntToStr(Done div 1048576) + ' of ' + IntToStr(Total div 1048576) + ' MB)';
  end;
end;

// 3. Cancel: ytool stops, deletes what it wrote and ends with code 130
procedure CancelButtonClick(CurPageID: Integer; var Cancel, Confirm: Boolean);
begin
  if Running then
  begin
    Cancel := False;
    Confirm := False;
    CancelAsked := True;
    WizardForm.StatusLabel.Caption := 'Cancelling...';
    SetEvent(CancelEvent);
  end
  else if Unpacked then   // too late: Inno ends in a moment
  begin
    Cancel := False;
    Confirm := False;
  end
  else if Closing then
  begin
    Confirm := False;
    Closed := True;
  end;
end;

// 4. Unpack before Inno installs anything: here the setup can still be cancelled
//    (a [Run] program cannot be, and nobody looks at its exit code)
procedure CurStepChanged(CurStep: TSetupStep);
var
  Code: Integer;
  Name: String;
begin
  if CurStep <> ssInstall then
    Exit;
  Name := 'setup-' + IntToStr(Random(1000000000));
  CancelEvent := CreateEvent(0, True, False, 'Local\ytool-cancel-' + Name);
  Running := True;
  if not ExecAndLogOutput(ExpandConstant('{tmp}\ytool.exe'),
    'decode -bar -cancel:' + Name + ExpandConstant(' "{src}\{#Archive}" "{app}"'), '',
    SW_SHOWNORMAL, ewWaitUntilTerminated, Code, @YtoolLine) then
    LastText := SysErrorMessage(Code);
  Running := False;
  CloseHandle(CancelEvent);
  Unpacked := Code = 0;
  if not Unpacked then
  begin
    if Code <> 130 then
      SuppressibleMsgBox('The game could not be unpacked:' + #13#10 + LastText,
        mbCriticalError, MB_OK, IDOK);
    Closing := True;
    WizardForm.Close;   // ends the setup with nothing installed
    if not Closed then
      Abort;            // a silent setup has no window to close
  end;
end;
```

## Notes

- **Why not `[Run]`?** Inno turns Cancel off there, and it does not look at the exit code: a damaged
  `.ytp` would end in "Setup has finished". `CurStepChanged(ssInstall)` runs before anything is
  installed, so an error or a cancel leaves no shortcut and no uninstaller.
- **Put `-cancel` and `-bar` before the file names.**
- **Reinstalling over an old copy:** a cancel or an error deletes the files ytool had already
  replaced. Files that are not in the `.ytp`, such as saves, stay.
- **Uninstall deletes the whole folder** (`[UninstallDelete]`), saves included. Change that line if the
  game keeps them there, and do not set `AllowRootDirectory=yes`.
- **Silent installs:** use `/VERYSILENT /SUPPRESSMSGBOXES`. An error, or too little free space, ends the setup
  with an exit code other than 0. Without `/SUPPRESSMSGBOXES` the message waits for a click.
