# A BrikcPi3 BalanceBot élesztése

## BrickPi élesztés

Összeszereléshez, élesztéshez útmutató a [Dexter oldalán található](https://www.dexterindustries.com/brickpi3-tutorials-documentation/).

Miután a rikcPi3 össze van szerelve és bekapcsoltuk, akkor ezek az alapvető lépések szükségesek:

- PC-n csináltunk a MicroSD re WPA_supplicant.conf-ot, így tudunk perifériák nélkül kapcsolódni WiFi-n keresztül VPN-en. Ehhez root jogosultságokkal érdemes editort indítani, pl sudo nautilus. Alternatív lehetőség, hogy ethernet kábellel csatlakozunk a Pi-hez, belépünk browseres VPN-en keresztül és akkor sudo leafpad-del indítható root jogosultságokkal editor.
- A wpa_sullicant.conf fájl tartalmára példa: PÓTLANDÓ
- A Pi a dex.local:1 -en érhető el, a password robots1234
- A gyökérbe be kell tenni egy üres fájlt aminek a neve 'ssh'.
- Innenntől a Pi WiFi-n keresztül elérhető VPN-nel.

A boot gyökerébe betettünk egy új fájlt üresen: ssh.

Angry IP scanner: letölt, lehet vele IP-t keresni.

Lehet, hogy ez feleslege volt: sudo raspi-config -> Advanced -> VNC -> yes -> sudo reboot

realVNCviewer dex.local:1-en elérhető a cucc.

DI Software Update a Raspberry tálcájáról inditva.