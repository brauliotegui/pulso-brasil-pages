# Pulso Brasil

Página de informação do cliente que usa a YouTube Data API.

<a href="https://www.youtube.com"><img src="assets/yt_logo_fullcolor_almostblack_digital.png" alt="YouTube" height="40"></a>

O Pulso Brasil é um painel privado. Ele roda neste computador, para uma pessoa. O painel econômico já existe. A leitura de dados públicos do YouTube ainda não começou.

O cliente YouTube, quando for autorizado, vai ler metadados, contagens e comentários públicos de uma lista fixa de canais. O painel vai mostrar só totais, participações e variações. Não vai mostrar comentários, vídeos ou nomes de usuário.

Ao usar este cliente, a pessoa aceita os [termos de uso](terms.md) e a [política de privacidade](privacy.md).

- [Política de privacidade](privacy.md)
- [Termos de uso](terms.md)
- [Termos de Serviço do YouTube](https://www.youtube.com/t/terms)
- [Política de Privacidade do Google](https://policies.google.com/privacy)

Este cliente não é o site do YouTube e não é aprovado pelo YouTube. As notas calculadas a partir dos dados da API são produzidas pelo Pulso Brasil.

## O que o cliente faz com os dados

- Lê dados públicos com uma chave de API. Não pede login do Google.
- Não envia vídeos, não altera canais e não publica nada no YouTube.
- Guarda o texto de comentários, se a coleta for autorizada, em `data/restricted`, fora do git.
- Apaga ou atualiza esse texto em até 30 dias.
- Não guarda nomes de usuário e não traça perfil de quem comentou.
- Não infere posição política, religião ou outro atributo protegido de uma pessoa.
- Mantém o IEBE separado destes dados.

## Diagramas

![Arquitetura prevista](diagrams/architecture.png)

![Fluxo previsto de uso](diagrams/user_flow.png)
