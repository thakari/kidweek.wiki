### Hae status (kyselypäivä)

* // validoi token
* hae fb:stä käyttäjän perustiedot - jos ei löydy, palauta virhe 'väärä token'
* // hae status
* hae uusin pattern, jossa luontipäivä pienempi tai sama kuin kyselypäivä - jos ei löydy, palauta virhe (ei pitäisi tapahtua koskaan)
* hae patternin statusvektori
* ota päivän status vektorin kohdasta kyselypäivä-luontipäivä mod vektorin pituus
* // tarkista poikkeukset
* hae uusin poikkeus, jossa alkupäivä pienempi tai sama kuin kyselypäivä ja loppupäivä pienempi tai sama kuin kyselypäivä - jos ei löydy, skippaa muut
* jos poikkeuksen status on in ja päivän status out ja kyselypäivä on poikkeuksen alkupäivä, päivän status on moving in
* muuten jos poikkeuksen status on in ja päivän status out ja kyselypäivä on poikkeuksen loppu, päivän status on moving out
* muuten jos poikkeuksen status on out ja päivän status in ja kyselypäivä on poikkeuksen alkupäivä, päivän status on moving out
* muuten jos poikkeuksen status on out ja päivän status in ja kyselypäivä on poikkeuksen loppu, päivän status on moving in
* muuten päivän status on poikkeuksen status
* // palauta arvot
* palauta nimi ja päivän status

### Hae kavereiden statukset (kyselypäivä)
* // validoi token
* hae fb:stä käyttäjän perustiedot ja kaverilista - jos ei löydy, palauta virhe 'väärä token'
* // hae statukset
* hae statukset ja poikkeukset kaikille kavereille kuten yllä
* // palauta arvot
* palauta vektori kavereiden nimistä ja statuksista

### Hae kuukauden statukset (kuukausi, käyttäjä)
* // validoi token
* hae fb:stä käyttäjän perustiedot - jos ei löydy, palauta virhe 'väärä token'
* // hae statukset
* hae käyttäjän statukset ja poikkeukset kuukauden jokaiselle päivälle kuten yllä
* // palauta arvot
* palauta vektori kuukauden päivien statuksista käyttäjälle
