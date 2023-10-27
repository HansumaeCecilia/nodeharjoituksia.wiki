# Sivujen dynaaminen data

Eri sivujen dynaaminen data luodaan `app.js`-tiedoston reitityslohkoissa. Tietojen hakemiseen on luotu erilliset moduulit, jotta työt voidaan jakaa useamman sovelluskehittäjän kesken siten, että kukin koodaa omaa tiedostoaan. Tällöin vältytään yhdistämisvirheiltä (merge conflict). Seuraavissa kaavioissa on kuvattu, mitä tiedostoja, Handlebars-paikkamerkkejä ja näkymiä tai tauluja tietojen tuottamiseen tarvitaan.

### Kotisivu

Kotisivulla näkyy sähkön senhetkinen tuntihinta ja myöhemmin myös tiedot lämpötilasta ja tuulesta. Sivun alareunassa on selaimessa suoritettavalla koodilla toimiva kello ja kalenteri.

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/a40a69d9-57a7-4160-9aef-6d5bb107c3c9)

Kotisivun `index.handlebars` dynaaminen data tuotetaan alla olevan kaavion mukaisesti:

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/91a9468e-3053-464a-808e-c88a87471ba6)

Kotisivun renderöintiin tarvittavan datan hakemisessa tarvittava SQL-lause on määritelty tiedostossa `getHomePageData.js`. Kyselyn SQL-lause on `'SELECT price FROM public.current_prices'`.

Kotisivun dynaaminen data renderöidään``app.js`-tiedostossa seuraavasti:

```javascript
// Route to home page 
app.get('/', (req, res) => {

    // Handlebars needs a key to show data on a page, json is a good way to send it
    let homePageData = {
        'price': 0,
        'wind': 0,
        'temperature': 0
    };

    cprice.getCurrentPrice().then((resultset) => {

        // Set the price value according to the query
        homePageData.price = resultset.rows[0]['price']

        // Render index.handlebars and send dynamic data to the page
        res.render('index', homePageData)
    })
```

## Sähkön hinta tunneittain-sivu

Sivulla on taulukko, jossa näkyvä seuraavien tuntien sähkön hinnat:

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/8d672c2a-042e-4341-b9c8-aedf68aaa4f6)

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/9be4fa03-8461-4e19-9004-51b5fd51dd54)

Tämän sivun data saadaan näkymästä `hourly_page`. Näkymän kaikki rivit luetaan moduulin `getHourlyPageData.js` funktiolla `getCurrentPriceTable`. Tulokset renderöidään sivulle `app.js`-tiedoston reititysfuntkiolla `app.get(/hourly)` seuraavasti:

```javascript
app.get('/hourly', (req, res) => {

    // Data will be presented in a table. To loop all rows we need a key for table and for column data
    cpriceTable.getCurrentPriceTable().then((resultset) => {
        let tableData = resultset.rows
        let hourlyPageData = {
            'tableData': tableData
        };
        console.log(hourlyPageData)
        res.render('hourly', hourlyPageData)
    })
    
});
```