### Primeiro

Instale o Node.JS na sua máquina. Abaixo link do tutorial para fazer o procedimento.

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server

### Segundo

Inicie e configure ambos os servidores (slave e master) com o VLC HTTP:
https://wiki.videolan.org/Documentation:Modules/http_intf/#VLC_2.0.0_and_later

Depois de habilitada a interface web em ambas as máquinas você precisa somar o IP do Slave no arquivos .hosts do VLC no Master.

Veja tutorial do procedimento completo no link abaixo:

http://www.howtogeek.com/117261/how-to-activate-vlcs-web-interface-control-vlc-from-a-browser-use-any-smartphone-as-a-remote/

### Faça o download dos arquivos necessários

Faça o download do arquivo ZIP contendo os arquivos: 

https://github.com/brasadesign/node-vlc/archive/master.zip

Extraia, entre na pasta onde você extraiu e abra o arquivo app.js com um editor de texto.

Edite as variáveis do servidor escravo. Na linha 14, temos:

`var slave_url = 'http://192.168.0.103:8080';`

Coloque o IP do servidor escravo local.

Depois, faça o mesmo com as variáveis de login e nome de usuario. Sendo que o nome de usuário normalmente é vazio.

Na linha 16, temos:

`var slave_pass = '123456';`

### Configure a pasta de arquivos 

Para nosso script funcionar, precisamos ter uma pasta no servidor escravo e dentro dela, todos arquivos a serem reproduzidos divididos em sub-pastas por suas categorias: Libras, Legenda, Libras com legendas.

Crie essa pasta, depois abra o arquivo app.js novamente e edite a linha 17 com o endereço dessa pasta no servidor escravo.

No caso do Linux, ficaria por exemplo:

`var slave_dir = '/home/matheus/mp3';`

No caso Windows:

`var slave_dir = 'C:\\Users\\matheus\\Documents\\mp3\\';`

### Inicie a aplicação

No terminal, estando na pasta onde extraiu os arquivos JavaScript, digite o seguinte comando para iniciar:

`node app.js`

### Pronto

Agora é só selecionar um arquivo no VLC do servidor master e ele será reproduzido no escravo também.

### Controles de navegação

Foi implementado o "play", "pause", "stop" e o avançar e retroceder. Para pular para um trecho do vídeo pause ele antes clique no local da linha do tempo que deseja ir e depois de "play" novamente.

