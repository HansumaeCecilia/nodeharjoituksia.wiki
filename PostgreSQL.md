# Tietokantapalvelimen asennus

Tietokantapalvelimen perusasetukset ilmenevät seuraavasta taulukosta:

<html>
<body>
<!--StartFragment-->

Asetus | Arvo
-- | --
Asennushakemisto | C:\Program Files\PostgreSQL\15
Datahakemisto | C:\Program Files\PostgreSQL\15\data
Pääkäyttäjätunnus | postgres
Pääkäyttäjän salasana | Q2werty
TCP-portti | 5432
Kansallistus | Finnish - Finland
Operating System Account | NT AUTHORITY\NetworkService
Database Service | postgresql-x64-15
Command Line Tools Installation Directory | C:\Program Files\PostgreSQL\15
pgAdmin4 Installation Directory | C:\Program Files\PostgreSQL\15\pgAdmin 4
Stack Builder Installation Directory | C:\Program Files\PostgreSQL\15
.net-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\Npgsql
JDBC-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\pgJDBC
64 bit ODBC -tietokanta-ajurin hakemisto | C:\Program Files\PostgreSQL\psqlODBC
pgAgent-palvelun Windows-käyttäjätunnus | postgres
pgAgent-palvelun salasana | Q2werty
PgBouncer-hakemisto | C:\Program Files\PgBouncer
PgBouncer-portti | 6432

<!--EndFragment-->
</body>
</html>

## Suojausmuutokset

Windows-palomuuriin luotiin sääntö, joka sallii TCP-liikenteen porttiin 5432. Se tallennettiin nimellä PostgreSQL sisään tulevan liikenteen sääntöihin (Inbound rules).

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/5ca8b2d3-c0b8-4140-8e40-068dbc8a0560)

Valitse sisään tulevan liikenteen säännöt (1) ja luo uusi sääntö.

Sääntö kannattaa tehdä portille, jolloin mikä tahansa sovellus voi käyttää tietokantapalvelimen TCP-porttia.

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/da91a239-daf5-473a-b422-07594e4b995c)

Oletusasennuksena tehty palvelin kuuntelee TCP-porttia 5432.

Salli yhteydet:

![image](https://github.com/HansumaeCecilia/nodeharjoituksia/assets/122267926/8ed3f89c-1806-457e-b4a5-1cc1075e82e4)

Määrittele, missä verkoissa yhteys sallitaan: 1., kun kone on liitetty toimialueeseen, 2. yksityisissä verkoissa, kuten työryhmissä kotona tai työpaikalla, tai julkisissa verkoissa. Huomaa, että VMWarea käytettäessä saattaa käydä niin, että toimialueverkko (domain) voi muuttua yksityiseksi verkoksi (private) koneen sammuttamisen jälkeen. Tästä syystä kannattaa aina rastittaa vaihtoehdot 1 ja 2.

Anna säännölle kuvaava nimi ja tarvittaessa kirjoita kuvaus siitä, mitä varten sääntö on luotu.

Paikallisen lähiverkon (192.168.196.x) koneiden liikennöinti sallittiin lisäämällä `pg_hba.conf`-tiedostoon seuraava asetus:

```javascript
# Allow connections from local network
host	all		all		192.168.196.0/24	scram-sha-256
```

Vanhemmissa versioissa saattaa olla tarpeen myös määritellä palvelin käyttämään kaikkia verkkokortteja. Tämä tehdään postgresql.conf-tiedostoon:

```javascript
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
#superuser_reserved_connections = 3	# (change requires restart)
```