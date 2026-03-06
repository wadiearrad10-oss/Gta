{$CLEO}
0000:

:START
wait 0
if
Player.Defined($PLAYER_CHAR)
then
Player.AddWeapon($PLAYER_CHAR, 31, 500) // سلاح يشبه MP40
Player.AddWeapon($PLAYER_CHAR, 30, 500) // سلاح يشبه AK
Player.AddWeapon($PLAYER_CHAR, 34, 50)  // سنايبر
end
jump @START
