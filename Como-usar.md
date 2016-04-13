### Primeiro, instale o NodeJS na sua maquina. [https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server]

### Depois, inicie ambos os servidores (slave e master) com o VLC HTTP:
https://wiki.videolan.org/Documentation:Modules/http_intf/#VLC_2.0.0_and_later


### Faça o download dos arquivos necessários

Faça o download do arquivo ZIP contendo os arquivos: 
https://github.com/brasadesign/node-vlc/archive/master.zip

Extraia, entre na pasta onde você extraiu e abra o arquivo app.js com um editor de texto:

Edite as variaveis do servidor escravo. Na linha 14, temos:
`var slave_url = 'http://192.168.0.103:8080';`

Coloque o IP do servidor escravo local.

Depois, faça o mesmo com as variaveis de login e nome de usuario. Sendo que o nome de usuário normalmente é vazio.

### Configure a pasta de arquivos 

Para nosso software funcionar, precisamos ter uma pasta no servidor escravo com todos arquivos a serem reproduzidos.

Crie essa pasta no local que achar melhor, depois, você precisa abrir o arquivo app.js novamente e editar a linha 17 e editar com o endereço desse pasta no servidor escravo:

`var slave_dir = 'C:\\Users\\matheus\\Documents\\mp3\\';`

Estou usando barras invertidas porque meu servidor escravo roda Windows. No caso do Linux, ficaria por exemplo:
`var slave_dir = '/home/matheus/mp3';`

### Inicie a aplicação

Na pasta onde extraiu os arquivos JavaScript, digite o seguinte comando para iniciar:

`node app.js`

### Pronto, agora é só selecionar um arquivo no VLC do servidor master e ele será reproduzido no slave também!