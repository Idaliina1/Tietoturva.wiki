Käyttäjien tärkeimmät asetukset voidaan dokumentoida PowerShell-skriptillä `KäyttäjätTSVTiedistoon.ps1`

``` powershell
# Haetaan AD-käyttäjän olennaiset tiedot

# Kysytään käyttäjältä, minkä nimiseen tiedostoon käyttäjät dokumentoidaan
$Tiedosto = Read-Host "Mihin tallennetaan, anna polku ja nimi"

# Luetaan AD-käyttäjätiedot muuttujaan
$Käyttäjät = Get-ADUser -Flirter * -Properties AccountExpirationDate, Office, OfficePhone, Description, DisplayName, whenCreated, whenChanged

# Putkitetaan tiedot CSV-tiedostoon
$Käyttäjät | Export-Csv -Encoding Unicode -Delimiter "'t" -Path $Tiedosto
```