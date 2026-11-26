# /contrast TCP e UDP

TCP e UDP são protocolos de transporte
Protocolo de transporte é um conjunto de regras para enviar dados entre dois programas pela rede
TCP e UDP usam IP para levar os pacotes

Garantia de entrega
TCP confirma cada pacote recebido
UDP não confirma nenhum pacote
TCP reenvia o pacote que se perdeu
UDP deixa o pacote perdido para lá

Ordem
TCP entrega os pacotes na ordem em que foram enviados
UDP entrega os pacotes na ordem em que chegarem

Conexão
TCP abre uma conexão antes de enviar dados
UDP envia os dados sem abrir conexão

Velocidade
TCP é mais lento por causa das confirmações e da conexão
UDP é mais rápido por não ter essas etapas

Use TCP quando perder um dado estraga o resultado (página web, e-mail, arquivo)
Use UDP quando atraso é pior que perda (chamada de vídeo, jogo online, DNS)

! UDP não é "pior": ele só deixa a garantia para a aplicação decidir se quer
