# Política de privacidade

Atualizada em 24/12/2026.

<a href="https://www.youtube.com"><img src="assets/yt_logo_fullcolor_almostblack_digital.png" alt="YouTube" height="40"></a>

Esta política vale para o Pulso Brasil, o cliente privado que usa a YouTube Data API. O cliente roda neste computador, para uma pessoa. Não há site público do painel e não há outros usuários.

O Pulso Brasil usa YouTube API Services.

A [Política de Privacidade do Google](https://policies.google.com/privacy) descreve como o Google trata dados nos serviços dele, inclusive no YouTube.

Os [Termos de Serviço do YouTube](https://www.youtube.com/t/terms) também se aplicam. Os [termos de uso](terms.md) deste cliente estão em página própria.

## O que o cliente acessa

O cliente acessa somente dados públicos devolvidos pela YouTube Data API:

- identificação e contagens públicas de canais de uma lista fixa;
- lista de vídeos públicos desses canais;
- contagens públicas de visualizações, curtidas e comentários;
- texto público de comentários, somente depois da autorização exigida pelo YouTube para guardar notas derivadas.

O cliente não pede login do Google. Ele não acessa a conta YouTube de quem assiste, nem senha, e-mail, histórico ou dados privados de uma conta.

O cliente não usa cookies e não lê dados do aparelho de outras pessoas. Ele não exibe anúncios e não deixa terceiros veicularem conteúdo.

## O que o cliente guarda

A chave de API fica em `.env`, neste computador, e não entra no git.

Se a coleta de comentários for autorizada, o texto fica em `data/restricted`, pasta ignorada pelo git. Esse texto é apagado ou atualizado em até 30 dias.

O painel guarda e mostra apenas resultados agregados: contagens, participações e variações. Esses totais não incluem o texto do comentário nem o nome de quem comentou.

Notas calculadas pelo Pulso Brasil, se o YouTube autorizar que fiquem guardadas, podem permanecer por até 36 meses. Elas são marcadas como produzidas pelo Pulso Brasil, não pelo YouTube. Enquanto essa autorização não existir, essas notas não são calculadas nem guardadas.

O cliente não guarda nomes de usuário. Ele não traça perfil de uma pessoa e não infere posição política, religião, raça, orientação sexual, saúde ou outro atributo protegido.

## Com quem os dados são compartilhados

Os dados ficam neste computador. Não são vendidos e não são enviados a um serviço externo de inteligência artificial. O painel não é publicado.

O Google recebe as consultas feitas à API, como qualquer pedido à YouTube Data API.

## Como pedir exclusão

O operador deste computador pode apagar os arquivos locais a qualquer momento.

Quem comentou em um vídeo público pode pedir que um texto guardado localmente seja apagado. O pedido deve identificar o vídeo e a data aproximada do comentário, sem enviar dados além do necessário. O texto correspondente é apagado em até 7 dias, se ainda estiver guardado.

Como o cliente não usa login do Google, não há autorização de conta para revogar na [página de permissões do Google](https://security.google.com/settings/security/permissions). Essa página vale para aplicativos que acessam dados autorizados de uma conta.

## Contato

Dúvidas sobre esta política: pelo repositório do projeto, ao responsável pelo Pulso Brasil.

Veja também a [página do cliente](client.md) e os [termos de uso](terms.md).
