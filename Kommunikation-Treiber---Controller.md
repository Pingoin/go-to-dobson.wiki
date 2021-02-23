## Telegrammstruktur:
* Telegramme sind ASCII-Lesbar
* Roh-Daten werden in HEX-Format (kleine Buchstaben) übertragen
* Parameter werden durch ";" getrennt
* Telegramme enden mit "\n"
* die ersten zwei Zeichen enthalten den Befehlscode als HEX gefolgt von ";"
* Antworten werden unter dem Selben Befehl gesendet
* Controller schickt nicht ungefragt


## Befehlsliste:
* 00 -> Status
* 01 -> Positionsabfrage
* `02;az(64 bit Float);alt(64 bit Float)\n` -> Positionsvorgabe 