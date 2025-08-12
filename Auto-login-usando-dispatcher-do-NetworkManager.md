1. Crie um arquivo novo no diretório /etc/NetworkManager/dispatcher.d

```sh
touch 
```

1. Consiga o UUID da rede:

```sh
nmcli connection show
NAME           UUID                                  TYPE      DEVICE  
FIEP-CONV      918861f6-7534-49a1-a386-52950bc48d93  wifi      wlan0  
```

2. Crie um novo dispatcher `/etc/NetworkManager/dispatcher.d/fieplogin.sh`, depois edite o arquivo, adicione o código abaixo e mude o UUID e o caminho do script:

```sh
#!/bin/sh

status="$2"

if [ "$CONNECTION_UUID" = "918861f6-7534-49a1-a386-52950bc48d93" ]; then
  case $status in
    up)
      ping -qc 5 google.com || python /home/seu_usuário/fieplogin/main.py "usuario" "senha"
      ;;
  esac
fi
```

3. Mude as permissões do arquivo:

```sh
chmod +x /etc/NetworkManager/dispatcher.d/fieplogin.sh
```