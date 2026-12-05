# 🏢 Assistente Virtual – Escritório Contábil

Protótipo de chatbot com aparência de WhatsApp (modo escuro) que faz o **primeiro atendimento** de um escritório de contabilidade. Projeto desenvolvido como trabalho de faculdade.

🔗 **Demonstração:** `(https://hollandslevi83-cmyk.github.io/ChatBot_Contabil/)`

## O problema

Em muitos escritórios de contabilidade, as funcionárias atendem os clientes pelo WhatsApp pessoal, o que mistura vida pessoal e trabalho. A proposta é um assistente virtual que responda as demandas mais comuns e encaminhe para uma pessoa só quando for necessário.

## O que o bot faz

| Opção | Palavras-chave aceitas | Comportamento |
|---|---|---|
| 1️⃣ Segunda via de guia | guia, das, boleto, imposto, segunda via | Pede o CNPJ, valida 14 dígitos e entrega uma guia fictícia do DAS |
| 2️⃣ Envio de documentos | documento, enviar, arquivo, nota fiscal | Informa que o material será encaminhado ao contador responsável |
| 3️⃣ Horário de atendimento | horário, expediente, funcionamento | Segunda a sexta, das 8h às 17h |
| 4️⃣ Falar com atendente | atendente, humano, pessoa, contador | Simula a transferência para um atendente |

Se a mensagem não for entendida, o bot avisa e mostra o menu novamente. Ele nunca fica sem resposta.

Também é possível digitar apenas o número da opção. As palavras-chave funcionam sem acento e sem diferenciar maiúsculas de minúsculas.

## Como funciona

O bot usa duas técnicas, ambas em JavaScript puro:

1. **Detecção por palavras-chave:** a mensagem é normalizada (minúsculas, sem acentos) e comparada com listas de palavras de cada intenção. Ficam no objeto `INTENCOES`.
2. **Máquina de estados:** a variável `estado` controla fluxos de várias etapas. Hoje existem dois estados:
   - `menu`: o bot interpreta a mensagem por palavras-chave.
   - `aguardando_cnpj`: a próxima mensagem é tratada como CNPJ. Se for válida, o bot entrega a guia e volta para `menu`. Se não, pede de novo.

Detalhes de interface:

- Balão de "digitando..." (1 a 1,5 s) antes de cada resposta
- Horário (HH:MM) em cada mensagem
- Rolagem automática e envio com Enter ou botão
- Layout responsivo, com largura máxima de 450px (formato de celular)

## Estrutura do projeto

```
├── index.html   # HTML, CSS e JavaScript em um único arquivo
└── README.md
```

Não há frameworks, bibliotecas externas, servidor, backend nem chamadas de rede.

## Como executar

**Localmente:** baixe o `index.html` e abra no navegador com um duplo clique.

**Online (GitHub Pages):**

1. Crie um repositório público e envie o `index.html`.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Salve e aguarde 1 a 2 minutos. O link aparecerá na própria tela.

## Como adicionar um novo fluxo

1. Inclua a intenção em `INTENCOES` (número do menu e palavras-chave).
2. Acrescente a opção ao texto `TEXTO_MENU`.
3. Crie um novo `case` no `switch` da função `responder()`.
4. Se o fluxo tiver várias etapas, crie um estado novo (por exemplo, `aguardando_ano`) e trate-o no início de `responder()`.

## Privacidade (LGPD)

Nenhum dado é armazenado. O que o usuário digita, inclusive o CNPJ, existe apenas na memória da página e desaparece ao recarregá-la ou fechá-la. Não há `localStorage`, cookies nem envio a servidores. Isso segue o princípio da minimização de dados.

## Limitações do protótipo

- A guia do DAS é **fictícia**; o bot não consulta nenhum cadastro real.
- A validação do CNPJ confere apenas a quantidade de dígitos (14), não o dígito verificador.
- O envio de documentos e a transferência para atendente são simulados.
- O bot entende apenas as palavras-chave cadastradas, não interpreta linguagem natural.

## Próximos passos

- Integrar com a API oficial do WhatsApp Business (Cloud API) para uso real
- Conectar a um sistema do escritório para localizar clientes e guias reais
- Validar o dígito verificador do CNPJ
- Registrar atendimentos com consentimento e base legal adequados
- Avaliar IA apenas para entender mensagens livres, mantendo regras fixas nos fluxos críticos

## Tecnologias

HTML5, CSS3 e JavaScript (ES6+), sem dependências.

## Autoria

Desenvolvido por **LEVI LAEL H. DA SILVA** · CIÊNCIA DA COMPUTAÇÃO · UNINASSAU · 2026
