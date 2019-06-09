Welcome to the M2UF4_EAF1_RA1 wiki!

# **1 Instal.lació SGBD Postgresql en entorn virtual**

---

**1.** Instal.lació d’un sgbd Postgresql en un entorn virtual Ubuntu Server 16.04.03

**2.** Aneu a la pàgina: https://www.ubuntu.com/download/server i descarregeu la darrera versió
LTS de Server.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/pagina.png)

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/arxiu.png)

**3.** A partir d’una instal.lació mínima, feu la instal.lació dels paquets necessaris per poder
funcionar (paquet LAMP).

**4.** Per facilitar la feina i fer més intuitiu i visual el sistema, instal.leu i configureu un escriptori gràfic. Es recomana utilitzar XFCE (el més lleuger i menys ocupa).

 - _sudo apt-get install xfce4 xfce4-goodies_

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/goodies.png)

Per iniciar l'escriptori realitzarem la seguent comanda: 
 
 - _startxfce4_

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/goodiestart.png)

**5.** Es recomana així mateix instal.lar els programes Synaptic (gestió de paquets) i geany
(editor de text).

  - sudo apt install synaptic -y

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/synaptic1.png)

  - sudo add-apt-repository ppa:geany-dev/ppa 

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/synaptic2.png)

  - sudo apt update 

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/synaptci3.png)

  - sudo apt install geany geany-plugin-* -y

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/geanyinstall.png)

# **2 Configuració sistema**

---

Per motius de seguretat i exemple de bones pràctiques, es crearan tres usuaris diferents en
el sistema i en el SGBD ( però com detallem no tindran els mateixos permisos en un lloc que en
l’altre).

**1.** **AdministradorSistema** : tindrà els permisos de root en el sistema ( en particular
instal.lar programas, accedir carpetes del sistema, crear usuaris...), però en el SGBD
serà un usuari «normal».

Crearem un nou usuari - `sudo useradd -u 0 -o -g 0 AdministradorSistema`
Afegirem pw - `sudo passwd AdministradorSistema`

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/admincreate.png)

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/adminpw.png)

**2.** AdministradorBD: en el sistema tendrà permisos de usuari normal i en la base de Dades
«superuser»: podra crear bases de dades, crear taules i crear usuaris/roles.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/adminbd.png)

**3.** Usuari: No tindrà permisos especials ni en el sistema ni en el SGBD, però podra accedir a
tots dos.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/user.png)

# **3 Configuració SGBD Postgresql**

---

Per defecte el SGBD Posgresql crea un usuari postgres al sistema, una base de
dades postgres i un usuari del gestor postgres. Per accedir a una base de dades s’utilitza la funció
psql base_de_dades. Això és una mica complicat i hem de procedir a configurar-lo i personalitzar-lo.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/postgresintall.png)

**1.** Per accedir per primer cop al SGBD haurieu d’entrar com usuari postgres utilitzant la
instrucció: sudo -i -u postgres, i un cop estem com usuari postgres fem psql per
connectarnos a la base de dades.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/postgresPsql.png)

**2.** Crear almenys una base de dades nova.

`CREATEDB mariodb;`

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/dbcreada.png)

**3.** Afegir almenys una base de dades. Podeu anar http://pgfoundry.org/projects/dbsamples/ i
descarregar la bases de dades de prova ( pagila). Trobareu un zip amb un fitxer sql,
schema i altre data.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/pagiladb.png)

- Entrarem dins del phppgadmin a `localhost/phppgadmin/`
Podrem verue la base de dades creada anteriorment.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/phppgadminlog.png)

- Crearem una nova base de dades `pagila`, on afegirem el fitxer `.sql` descarregat anteriorment

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/createpagiladb.png)

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/pujarscript.png)

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/arxiupagila.png)

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/executarcomanda.png)

- I aixi podrem visualitzar ja, tot el contingut de la base de dades **pagila**

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/taulapagila.png)

**4.** Configurar els permisos i roles segons la descripció feta en l’apartat 2.

- Amb la comanda `createuser --interactive (NOM)`, tot seguit ens dira unes preguntes de permisos les quals podrem respondre amb Y o N depenent de si volem que el usuari tingui aquells permisos o no.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/userpermissions.png)

- I també donarem una contraseña a cada usuari per seguretat.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/userspassw.png)

**5.** Instal.lar i configurar el programa phppgadmin: que ens donara accés via web al nostre gestor

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/installphppgadmin.png)

- Anirem al arxiu de configuració a `etc/phppgadmin/config.inc.php`

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/configuphpp.png)

- Editarem la linea `extra_login_security` a **false**

- Seguidament farem un restart del servidor i ja podrem accedir a `localhost/phppgadmin`

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/restart.png)

- Possarem les nostres dades d'autenticació del nostre usuari postgres

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/entrada.png)

- I ja serem dins

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/dins.png)

# **4 Utilització bàsica Postgresql**

---

Per acabar seria desitjable tindre nocions bàsiques sobre la utilització del terminal i
del nostre SGBD.

- En postgres un cop dins, si realitzem la comanda `/?` podrem veure totes les comandes que hi ha, i que fan cada una.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/exemple.png)

1. Cerqueu en internet i proveu les instruccions més usuals en consola del SGBD.( Ex:
\dt, \du, exit...)

2. Executeu algunes instruccions sql en el terminal del SGBD. ( les instruccions SQL
acaven en ;)

- La comanda `dt` dona una llista de taules

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/dt.png)

- Exit relitza un logout

3. Crear un fitxer sql, utilitzant per exemple geany, i carregar-lo des de consola utilitzant la
instrucció \i script1.sql ( vigileu el path). Podeu utilitzar com referència els fitxers de la
base de dades pagila descarregada en activitats anteriors.

4. Expliqueu alguns paràmetres de psql i el que fa realment ( sistema)

- Per aquesta pregunta la nostra respota es basa en una comanda `psql --help`
- La qual dona tota la informació sobre les posibles comandes que l'usuari utilitzarà.

![](https://github.com/mariocasanova/M2UF4_EAF1_RA1/blob/master/help.png)