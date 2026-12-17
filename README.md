# Compressor de arquivos

Deixa fotos e PDFs prontos para o SEI, para mandar por e-mail ou WhatsApp, para publicar em site ou para guardar. Funciona no navegador do computador ou do celular, sem instalar nada e sem criar conta.

**Privacidade:** os arquivos são processados no próprio aparelho e nunca são enviados para nenhum servidor.

## Como usar

1. **Escolha os arquivos:** fotos (JPG, PNG, WebP) e PDFs. Dá para clicar, arrastar ou colar com Ctrl+V.
2. **Diga para que vai usar:** Enviar para o SEI, Enviar por e-mail, WhatsApp, Publicar em site, Guardar com qualidade ou Do meu jeito.
3. **Baixe o resultado:** um arquivo por vez ou todos juntos num `.zip`.

Em "Comparar antes e depois" você vê a diferença na tela, inclusive em tamanho real.

## Enviar para o SEI

Segue a [Instrução Normativa nº 001/2021 da Alesc](https://leis.alesc.sc.gov.br/ato-normativo/22150), que define os padrões de digitalização para o SEI:

| Regra da norma | O que o app faz |
|---|---|
| Arquivos em PDF de até 20 MB (Anexo III) | Tudo sai em PDF. Um PDF que já tem até 20 MB fica intacto, com o texto pesquisável. |
| Arquivo maior é dividido em volumes (Anexo I, 2.1.4) | Divide sem perder qualidade em partes `_v1`, `_v2`… Como alternativa, comprime num arquivo só (aí o texto vira imagem). |
| Nome com abreviatura do tipo, número e ano (Anexo I, 4.1.3 e 4.1.4) | Monta o nome `Tipo_Número_Ano`, por exemplo `Of_012_2026.pdf`. Com vários arquivos, o primeiro é o principal e os demais viram `_anexo1`, `_anexo2`… |
| Fotografias em PDF (Anexo III) | Fotos de documentos viram páginas A4, num PDF único ou uma por arquivo. |
| Digitalizar em 300 dpi, com OCR, em PDF/A (Anexo II e 4.2) | O app não converte para PDF/A. Digitalize já nesse padrão no scanner. |

## Outras opções

Em "Ajustes avançados", fora do modo SEI:

- tamanho máximo de cada arquivo;
- qualidade e qualidade mínima aceitável;
- formato da foto;
- dimensões máximas;
- nitidez das páginas do PDF;
- informações guardadas na foto: data, câmera e local;
- nomes numerados;
- cor de fundo para imagens transparentes.

As escolhas ficam guardadas no navegador para a próxima vez.

## Como funciona por dentro

O app é um único arquivo, `index.html`, sem servidor. Ele usa três bibliotecas abertas, carregadas do cdnjs só quando precisa:

- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174: lê e desenha as páginas do PDF;
- [pdf-lib](https://pdf-lib.js.org/) 1.17.1: monta, divide e junta PDFs;
- [JSZip](https://stuk.github.io/jszip/) 3.10.1: monta o `.zip` do "Baixar tudo".

Fotos funcionam sem internet. PDF e `.zip` precisam de conexão.

## Testar no computador

Na pasta `Desktop/Apps`, a configuração `compressor` do `.claude/launch.json` abre o app em `http://localhost:8791`. Sem o Claude, rode:

```powershell
python -m http.server 8791 --bind 127.0.0.1 --directory compressor
```

## Publicar uma atualização

1. Crie uma branch para a mudança (`feature/...` ou `fix/...`).
2. Faça commits separados por assunto.
3. Envie a branch e teste no computador.
4. Depois de aprovado:
   - aumente `APP_VERSION` em `index.html`;
   - registre a mudança no `CHANGELOG.md`;
   - abra o pull request e faça o merge na `main`;
   - crie a tag da versão.

O que entra na `main` vai para o site em um ou dois minutos.
