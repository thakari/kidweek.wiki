### Hae status (kyselypäivä)

* // validoi token
* hae fb:stä käyttäjän perustiedot - jos ei löydy, palauta virhe 'väärä token'
* // hae status
* hae uusin pattern, jossa luontipäivä pienempi tai sama kuin kyselypäivä - jos ei löydy, palauta virhe (ei pitäisi tapahtua koskaan)
* hae patternin statusvektori
* ota status vektorin kohdasta kyselypäivä-luontipäivä mod vektorin pituus
* // palauta arvot
* palauta nimi ja status
