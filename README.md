# HEX Calculadora — calculadora de dosagem para WooCommerce

Plugin que insere uma calculadora de dosagem na página de produto e em qualquer página por shortcode. Converte a quantidade do produto e o volume de diluente em unidades de seringa (U-30, U-50 e U-100) sem sair da página.

| | |
| --- | --- |
| Plugin | `HEX Calculadora` |
| Versão | 2.0.0 |
| Tipo | Plugin WordPress com integração opcional ao WooCommerce |
| WordPress | 6.5 ou superior |
| PHP | 8.1 ou superior |
| WooCommerce | opcional — 7.1 ou superior quando usado na página de produto |
| Licença | Proprietária — ver `LICENSE.txt` |

## O que o plugin faz

- Registra os arquivos de estilo e script do componente e entrega a calculadora como web component autocontido.
- Exibe a calculadora em modal, aberta por botão, sem recarregar a página.
- Calcula a concentração a partir da massa do frasco e do volume de diluente, e converte o resultado para a graduação da seringa escolhida.
- Todo o cálculo acontece no navegador. O plugin não envia dado para servidor nenhum e não faz chamada externa.

## Onde a calculadora aparece

| Forma | Como usar | Observação |
| --- | --- | --- |
| Shortcode | `[hx_calculadora]` | Funciona em qualquer página ou post, com ou sem WooCommerce |
| Botão na página de produto | automático | Posicionado logo antes do botão de compra; exige WooCommerce ativo |

## Requisitos

- WordPress 6.5 ou superior.
- PHP 8.1 ou superior.
- WooCommerce 7.1 ou superior apenas para o botão na página de produto. O shortcode funciona sem o WooCommerce.

## Instalação

1. Envie o arquivo ZIP em **Plugins → Adicionar novo → Enviar plugin** e ative.
2. No produto ou na página desejada, insira o shortcode `[hx_calculadora]` ou use o botão automático da página de produto.

## Configuração

O plugin não tem tela de configuração e não grava nenhuma opção no banco. O tema visual e a cor de destaque são atributos fixos do componente. Para mudar cor ou tema, é preciso ajustar o código do plugin.

## Limitações

- Não há painel de administração nem opção persistida: cor e tema não são editáveis pela interface.
- Não há tradução — os textos são os do componente, em português.
- O resultado do cálculo é orientação de conversão, não recomendação clínica. Cada produto responde por suas próprias instruções de uso.
- O plugin depende do JavaScript do componente carregar; com o script bloqueado, a calculadora não abre.

## Desinstalação

Desativar e excluir o plugin não deixa resíduo: nenhuma opção, transient ou meta é gravada.

## Licença e suporte

Uso licenciado, conforme `LICENSE.txt`. Suporte por e-mail: contato@hexcommerce.com.br
