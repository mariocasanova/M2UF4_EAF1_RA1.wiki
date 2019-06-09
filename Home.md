Welcome to the M2UF4_EAF1_RA1 wiki!

# **1 Instal.lació SGBD Postgresql en entorn virtual**

---

**1.** Instal.lació d’un sgbd Postgresql en un entorn virtual Ubuntu Server 16.04.03

**2.** Aneu a la pàgina: https://www.ubuntu.com/download/server i descarregeu la darrera versió
LTS de Server.

pagina
arxiu


**3.** A partir d’una instal.lació mínima, feu la instal.lació dels paquets necessaris per poder
funcionar (paquet LAMP).

**4.** Per facilitar la feina i fer més intuitiu i visual el sistema, instal.leu i configureu un escriptori gràfic. Es recomana utilitzar XFCE (el més lleuger i menys ocupa).

 - _sudo apt-get install xfce4 xfce4-goodies_

goodies

Per iniciar l'escriptori realitzarem la seguent comanda: 
 
 - _startxfce4_

goodiestart

**5.** Es recomana així mateix instal.lar els programes Synaptic (gestió de paquets) i geany
(editor de text).

  - sudo apt install synaptic -y

synaptic1

  - sudo add-apt-repository ppa:geany-dev/ppa 

synaptic2

  - sudo apt update 

synaptic3

  - sudo apt install geany geany-plugin-* -y

geanyinstall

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

admincreate
adminpw

**2.** AdministradorBD: en el sistema tendrà permisos de usuari normal i en la base de Dades
«superuser»: podra crear bases de dades, crear taules i crear usuaris/roles.

adminbd

**3.** Usuari: No tindrà permisos especials ni en el sistema ni en el SGBD, però podra accedir a
tots dos.

user

# **3 Configuració SGBD Postgresql**

---

Per defecte el SGBD Posgresql crea un usuari postgres al sistema, una base de
dades postgres i un usuari del gestor postgres. Per accedir a una base de dades s’utilitza la funció
psql base_de_dades. Això és una mica complicat i hem de procedir a configurar-lo i personalitzar-lo.

postgresintall

**1.** Per accedir per primer cop al SGBD haurieu d’entrar com usuari postgres utilitzant la
instrucció: sudo -i -u postgres, i un cop estem com usuari postgres fem psql per
connectarnos a la base de dades.

postgresPsql

**2.** Crear almenys una base de dades nova.

`CREATEDB mariodb;`

dbcreada

**3.** Afegir almenys una base de dades. Podeu anar http://pgfoundry.org/projects/dbsamples/ i
descarregar la bases de dades de prova ( pagila). Trobareu un zip amb un fitxer sql,
schema i altre data.

pagiladb

- Entrarem dins del phppgadmin a `localhost/phppgadmin/`
Podrem verue la base de dades creada anteriorment.

phppgadminlog

- Crearem una nova base de dades `pagila`, on afegirem el fitxer `.sql` descarregat anteriorment

createpagiladb

pujarscript

arxiupagila

executarcomanda

I aixi podrem visualitzar ja, tot el contingut de la base de dades **pagila**

taulapagila

**4.** Configurar els permisos i roles segons la descripció feta en l’apartat 2.

Amb la comanda `createuser --interactive (NOM)`, tot seguit ens dira unes preguntes de permisos les quals podrem respondre amb Y o N depenent de si volem que el usuari tingui aquells permisos o no.

userpermissions

I també donarem una contraseña a cada usuari per seguretat.

userspasswd

**5.** Instal.lar i configurar el programa phppgadmin: que ens donara accés via web al nostre
gestor

installphppgadmin

# **4 Utilització bàsica Postgresql**

---

Per acabar seria desitjable tindre nocions bàsiques sobre la utilització del terminal i
del nostre SGBD.

1. Cerqueu en internet i proveu les instruccions més usuals en consola del SGBD.( Ex:
\dt, \du, exit...)

2. Executeu algunes instruccions sql en el terminal del SGBD. ( les instruccions SQL
acaven en ;)

3. Crear un fitxer sql, utilitzant per exemple geany, i carregar-lo des de consola utilitzant la
instrucció \i script1.sql ( vigileu el path). Podeu utilitzar com referència els fitxers de la
base de dades pagila descarregada en activitats anteriors.

4. Expliqueu alguns paràmetres de psql i el que fa realment ( sistema)