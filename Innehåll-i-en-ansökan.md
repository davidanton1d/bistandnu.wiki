
## Format på frågor
Det verkar finnas fyra format på frågor: ja/nej, ja/nej med ett eller flera textfält om ja, endast text samt numeriska värden (belopp och antal).

Med utgång från Vansbros ansökningsformulär, eftersom det råkar vara numrerat:
* ### Personuppgifter
  * Sökande
    * Efternamn; text
    * Förnamn; text
    * Personnummer; text m. validering
    * Civilstånd; Ensamstående/Inneboende/Sammanboende/Gift
    * Telefonnummer
    * E-post
  * Medsökande
    * Efternamn; text
    * Förnamn; text
    * Personnummer; text m. validering
    * Civilstånd; Ensamstående/Inneboende/Sammanboende/Gift
  * Hemmavarande barn eller övriga hushållsmedlemmar (multiple)
     * Efternamn; text
     * Förnamn; text
     * Personnummer; text m. validering
    
* ### Bostad
  * Gatuadress; text
  * Postnummer; text m. validering
  * Ort (Kan hämtas från postnummer?)
  * Hyresvärd; text
  * Kontraktsinnehavare; text (personnummer? oklart)
  * Boendetyp; Eget hus/Bostadsrätt/Hyrd bostad/Hyrd i andra hand/Inneboende/Hos föräldrar/Fritext
  * Antal rum; numeriskt
  * Antal kvadratmeter; numeriskt
  * Vad ingår i hyran? flerval: el, vatten, värme, ev flera
  * Har ni bostadsbidrag?; ja/nej
  * Har ni sökt bostadsbidrag?; ja/nej

* ### Ansökan avser
  * Flerval:  
    * Uppehälle
    * Elräkning, belopp; numeriskt
    * Läkarvård/medicin, belopp; numeriskt
    * Hyra, belopp; numeriskt
    * Arbetsresor, belopp; numeriskt
    * Fackföreningsavgift, belopp; numeriskt
    * Barnomsorg, belopp; numeriskt
    * Övrigt, belopp; numeriskt
    * Hemförsäkring, belopp; numeriskt

* ### Sysselsättning/försörjning 2 månader tillbaka
  * Sökande
    * Från och med; datum
    * Till och med; datum
    * Typ; arbete/utbildning/sjukskrivning/pension/arbetslös/egenföretagare
      * Om arbetslös:
        * Kontaktperson på Arbetsförmedlingen
        * Inskrivningsdatum
        * Tillhör du A-kassa; ja/nej
          * Om ja:
            * Namn på A-kassa; dropdown
            * Har du rätt till A-kassa?
      * Om arbete, utbildning eller egenföretagare: 
        * Namn på arbete/utbildning/företag; fritext
    * Din högsta utbildning
    * Datum för sista utbildningsdag?
    * Din senaste arbetsgivare
    * Datum för sista arbetsdag

  * Medsökande
    * Från och med; datum
    * Till och med; datum
    * Typ; arbete/utbildning/sjukskrivning/pension/arbetslös/egenföretagare
      * Om arbetslös:
        * Kontaktperson på Arbetsförmedlingen
        * Inskrivningsdatum
        * Tillhör du A-kassa; ja/nej
          * Om ja:
            * Namn på A-kassa; dropdown
            * Har du rätt till A-kassa?
      * Om arbete, utbildning eller egenföretagare: 
        * Namn på arbete/utbildning/företag; fritext
    * Din högsta utbildning
    * Datum för sista utbildningsdag?
    * Din senaste arbetsgivare
    * Datum för sista arbetsdag

* ### Inkomster
För varje fält:
* datum och belopp för senaste betalning
* datum och belopp för nästa betalning

* Sökande
  * Lön efter skatt; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Arbetslöshetsersättning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Sjuk- och aktivitetsersättning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Sjukpenning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Föräldrapenning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Pension; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Underhållsstöd/-bidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Barnbidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Studiestöd; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Bostadsbidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Övrigt; datum och belopp för senaste betalning, datum och belopp för nästa betalning
* Medsökande
  * Lön efter skatt; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Arbetslöshetsersättning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Sjuk- och aktivitetsersättning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Sjukpenning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Föräldrapenning; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Pension; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Underhållsstöd/-bidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Barnbidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Studiestöd; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Bostadsbidrag; datum och belopp för senaste betalning, datum och belopp för nästa betalning
  * Övrigt; datum och belopp för senaste betalning, datum och belopp för nästa betalning

* ### Tillgångar
  * Bankmedel; ja/nej + värde
  * Aktier; ja/nej + värde
  * Fonder i Sverige; ja/nej + värde
  * Fonder utomlands; ja/nej + värde
  * Bil; ja/nej + märke, årsmodell, inköpsdatum, inköpspris, värde
  * Båt; ja/nej + märke, årsmodell, inköpsdatum, inköpspris, värde
  * MC; ja/nej + märke, årsmodell, inköpsdatum, inköpspris, värde
  * Husvagn; ja/nej + märke, årsmodell, inköpsdatum, inköpspris, värde
  * Annat fordon; ja/nej + märke, årsmodell, inköpsdatum, inköpspris, värde
  * Bostadsrätt/villa i Sverige; inköpsår, inköpspris, värde
  * Bostadsrätt/villa utomlands; inköpsår, inköpspris, värde
  * Annat; vad, värde

* ### Skulder
(Möjlighet till flera rader)
  * Fordringsägare
  * Belopp

* ### Utbetalningsinformation
  * Utbetalning till, namn; fritext + checkbox "samma som sökande"
  * Utbetalning till, personnummer; fritext + checkbox "samma som sökande"
  * Utbetalningstyp; bankkonto/utbetalningsavi
    * Om bankkonto
      * Bank; text
      * Clearingnummer; text
      * Kontonummer; text
    * Om avi
      * Adress
      * Postnummer
      * Ort

* Försäkran och underskrift
  * Tillåt socialtjänsten att hämta information som kan behövas från: (ja till alla/nej till alla)
    * Arbetsförmedling; ja/nej
    * A-kassa; ja/nej
    * Arbetsgivare/arbetsplats; ja/nej
    * Pensionsmyndigheten; ja/nej
    * Skatteverket; ja/nej
    * Försäkringskassan; ja/nej
    * Bilregister; ja/nej
    * SFI; ja/nej
    * Kommunens integrationskontor eller motsvarande; ja/nej
    * Migrationsverket; ja/nej
  * Datum för signering
  * Ort för signering
  * Namnteckning sökande
  * Namnförtydligande sökande
  * Namnteckning medsökande
  * Namnförtydligande medsökande