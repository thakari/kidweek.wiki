### Hae status (kyselypäivä)

* // validoi token
* hae fb:stä käyttäjän perustiedot - jos ei löydy, palauta virhe 'väärä token'
* // hae status
* hae uusin pattern, jossa luontipäivä pienempi tai sama kuin kyselypäivä - jos ei löydy, palauta virhe (ei pitäisi tapahtua koskaan)
* hae patternin statusvektori
* ota päivän status vektorin kohdasta kyselypäivä-luontipäivä mod vektorin pituus
* // tarkista poikkeukset
* hae uusin poikkeus, jossa alkupäivä pienempi tai sama kuin kyselypäivä ja loppupäivä pienempi tai sama kuin kyselypäivä
* jos poikkeuksen status on in ja päivän status out ja kyselypäivä on poikkeuksen alkupäivä, päivän status on moving in
* jos poikkeuksen status on in ja päivän status out ja kyselypäivä on poikkeuksen loppu, päivän status on moving out
* jos poikkeuksen status on out ja päivän status in ja kyselypäivä on poikkeuksen alkupäivä, päivän status on moving out
* jos poikkeuksen status on out ja päivän status in ja kyselypäivä on poikkeuksen loppu, päivän status on moving in
* jos poikkeuksen status on in ja päivän status out, päivän status on in
* jos poikkeuksen status on out ja päivän status in, päivän status on out
* // palauta arvot
* palauta nimi ja päivän status
