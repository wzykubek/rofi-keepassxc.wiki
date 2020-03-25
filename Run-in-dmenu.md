##### This script is designed for rofi but if you want you can run it in your dmenu in few easy steps.

* Open `rofi-keepassxc` file.
* Now remove **6th** line.
* In this place paste this line:
```bash
DBPASS=$(printf | dmenu -i -p "Enter your database password" -P)
```

## Warning!
To use `-P` dmenu flag you must have [this patch for dmenu](https://tools.suckless.org/dmenu/patches/password/).
This is required to hide password characters. You can remove this flag and allow other people to login into your database. ( -_-)旦~