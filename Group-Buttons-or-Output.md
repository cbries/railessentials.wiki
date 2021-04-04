I do have a `Segmentdrehscheibe` which I control with an `Arduino`-based control unit, the addresses are `1024`-`1028`, see [Source of Arduino ino](https://github.com/cbries/modeling/blob/9dd7b53d00da23b601214f02a46242f60591d7b9/Konfigurationen/Segmentdrehscheibe/MotorDccUno/MotorDccUno.ino#L107). In the plan three buttons are added to change the outgoing path of the `Segmentdrehscheibe`:

![Buttons Group 01](https://raw.githubusercontent.com/cbries/railessentials/master/docs/assets/img/buttons-group01.png)

In the `Accessory`-dialog a new column is added, named `Group`. Enter the same group name for all of this three button, and a new group is set.

![Buttons Group 02](https://raw.githubusercontent.com/cbries/railessentials/master/docs/assets/img/buttons-group02.png)

Now, when you click one of theses buttons, the button is toggled and all other buttons of this group get be disabled.

*REMARK* Only `Buttons` (i.e. `Output` plan items) are supported in the moment. Do you need more? Tell me by [opening an new issue](https://github.com/cbries/railessentials/issues/new).