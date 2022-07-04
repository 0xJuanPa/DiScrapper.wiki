
# Acerca De:

El proyecto ha sido desarrollado en python 3.10.5 siguiendo los requerimientos de [scrapper.pdf](https://github.com/matcom/sistemas-distribuidos-2022/blob/main/proyectos/scrapper.pdf) amparado en el siguiente paper [paper-ton.pdf](https://github.com/0xJuanPa/DiScrapper/files/9034393/paper-ton.pdf)

![chord-10](https://user-images.githubusercontent.com/93363464/177032585-15a756ab-7cf9-4185-a60c-573e61137d17.png)

`Esta imagen ha sido creada mediante la herramienta de debug en tiempo real testnet_visualizer.py hecha con streamlit`

# Requisitos

**Necesarios:**
* **Python 3.10**

**Opcionales de Seguridad:**
* **defusedxml**, para monkeypatchear las vulnerabilidades de serializado xml presentes en python, refierase a [Vulnerabilidades XML Python](https://docs.python.org/es/3/library/xml.html#xml-vulnerabilities). Es opcional si se usa en una red de confianza y el proyecto se ejecuta normalmente sin ella.


**Opcionales de Debug:**
* **pyopenssl**, para generar los certificados y claves privadas mediante los scripts de debug. 
* **streamlit**, para la interfaz en tiempo real de los nodos con su contenido y grafo de la red superpuesta.
* **graphviz** (depende de los binarios de graphviz [GraphViz Binaries Download](https://graphviz.org/download/)), para la creacion de los grafos de la overlay network

# Como Ejecutarlo?

**Clonamos el codigo y nos posicionamos en la carpeta del codigo**
```
git clone https://github.com/0xJuanPa/DiScrapper
cd DiSrapper
```

**Instalamos los requisitos opcionales**

```
pip install -r opt_dbg_requirements.txt
pip install -r opt_security_requirements.txt
```


**Nos movemos hacia la carpeta con el codigo fuente**
```
cd src
```

**Annadimos la carpeta actual al PYTHONPATH (para que los submodulos esten disponibles sin instalarlos) con el siguiente comando**

En Linux
```
export PYTHONPATH="${PYTHONPATH}:${pwd}"
```

En Windows
```
$env:PYTHONPATH="${PYTHONPATH};${pwd}"
```

**Activar el modo debug en el proceso**

En Linux
```
export DEBUG="debug_visualizer_ip_adrr:port"
```

En Windows
```
$env:PYTHONPATH="debug_visualizer_ip_adrr:port"
```


**Lavantar un nodo**

Se abrira una consola con la que podra interactuar

```
python DiSboot.py  -h


usage: DiSboot.py [-h] [--interface INTERFACE] [--baseport BASEPORT] [--joinport JOINPORT] [--ca-path CA_PATH] [--cert-path CERT_PATH] [--key-path KEY_PATH]

Boots a DiSnode

options:
  -h, --help            show this help message and exit
  --interface INTERFACE
                        Interface to listen on
  --baseport BASEPORT   Base port
  --joinport JOINPORT   Port of the node to join
  --ca-path CA_PATH     Path to the CA certificate
  --cert-path CERT_PATH
                        Path to the certificate
  --key-path KEY_PATH   Path to the key


```

**Levantar una testnet en la red looback**

Se abriran tantas consolas como los parametros indiquen y los nodo se conectaran el n al n+1 o todos a uno si se especifica, (este script no ha sido probado en linux, depende de la consola q se use)


```
usage: testnet_boostrapper.py [-h] [--baseport BASEPORT] [--bootstrap_node_count BOOTSTRAP_NODE_COUNT] [--secure SECURE] [--stepsize STEPSIZE] [--joinport JOINPORT]

Bootstrap a testnet

options:
  -h, --help            show this help message and exit
  --baseport BASEPORT   Base port
  --bootstrap_node_count BOOTSTRAP_NODE_COUNT
                        Number of bootstrap nodes
  --secure SECURE       Use secure communication
  --stepsize STEPSIZE   Stepsize for bootstrap nodes
  --joinport JOINPORT   Port of the node to join

```




**Levantar el visualizador:**

Se abrira una pestanna en su navegador

```
python tesnet_visualizer.py
```


# Como comunicarse con los nodos?

* En cada consola tiene un menu donde puede realizar distintas operaciones y observar los logs

```
j. JOIN
l. LOGLEVEL
f. FIND ID
s. SAVE VALUE
x. SHUTDOWN
Empty to print contents
Enter your choice:
```

* Mediante api REST [Clean_URL](https://en.wikipedia.org/wiki/Clean_URL)

  * Metodo JOIN/ip/puerto
  * Metodo SCRAP/depth/url
  * Metodo LIST
  * Metodo GET/id_o_url
  * Metodo DELETE/depth/id_o_url

Tenga en cuenta que su cliente debe seguir las redirecciones

Ejemplo

```
curl -L --ssl-no-revoke  "https://127.0.0.1:4442/SCRAP/2/https://goo.gle"
```








