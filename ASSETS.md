# Guia de ativos do portfólio

Ativos são os arquivos que não são código nem texto: fotos, capturas de tela, diagramas, PDFs e a chave do formulário. O site é construído com **placeholders** (blocos em grafite e âmbar com o mesmo tamanho) no lugar de cada um, então **nada bloqueia o desenvolvimento**. Cada ativo só precisa estar pronto na etapa indicada.

## 1. Regras que valem para todas as imagens

- **Formato final: WebP.** É muito mais leve que PNG/JPG e o site é pensado para isso (carregamento rápido).
- **Como converter (sem instalar nada):** abra [squoosh.app](https://squoosh.app), arraste a imagem, escolha **WebP** no painel da direita, qualidade **80**, e em "Resize" limite a largura a **1600 px** para capturas de tela (e 1200 px para a foto pessoal). Clique em baixar.
- **Nomes de arquivo:** tudo em minúsculas, sem acento, sem espaço, com hífen. Exemplo: `plantguard-montagem.webp`. Os nomes esperados estão na tabela de cada item.
- **Pasta de destino:** `src/assets/img/projects/` para projetos e `src/assets/img/` para a foto pessoal. Basta copiar o arquivo para lá; eu ligo tudo ao site.
- **Capturas de tela no Windows:** `Win + Shift + S`, selecione a área e cole no Paint para salvar como PNG. Para telas de site, abra a página no navegador em janela de ~1440 px de largura, com dados de exemplo, sem abas, favoritos ou notificações aparecendo.
- **Cuidado com dados pessoais:** não use capturas que mostrem e-mails, telefones, nomes de terceiros ou dados reais.

## 2. Resumo: o que falta e quando

| Ativo | Arquivo esperado | Etapa | Situação |
|---|---|---|---|
| Foto pessoal | `src/assets/img/profile.webp` | 3 | pendente |
| PlantGuard: foto da montagem | `src/assets/img/projects/plantguard-montagem.webp` | 5 | pendente |
| PlantGuard: diagrama de blocos | `src/assets/img/projects/plantguard-diagrama.webp` | 5 | pendente |
| PlantGuard: capa | `src/assets/img/projects/plantguard-cover.webp` | 5 | pendente (pode ser uma cópia da foto da montagem) |
| WeekndCar: capturas | `weekndcar-home.webp`, `weekndcar-catalogo.webp` e `weekndcar-cover.webp` | 5 | pendente |
| WeekndCar: recorte da UML | `weekndcar-uml.webp` | 5 | pendente |
| Portfólio v1: capturas | `portfolio-v1-dark.webp`, `portfolio-v1-light.webp` e `portfolio-v1-cover.webp` | 5 | pendente |
| MediFind: capturas | `medifind-login.webp`, `medifind-agenda.webp`, `medifind-avaliacao.webp` | 5 | **pronto** (extraídas da documentação do projeto) |
| MediFind: vídeo de pitch | link do YouTube (não listado) | 5 | pendente |
| Currículo em português | `public/cv/Gabriel-Carvalho-Soares-CV-pt.pdf` | 4 | pendente |
| Currículo em inglês | `public/cv/Gabriel-Carvalho-Soares-CV-en.pdf` | 4 | pendente |
| Chave do Web3Forms | arquivo `.env` (não vai para o GitHub) | 6 | pendente |

## 3. Passo a passo de cada item

### 3.1 Foto pessoal (Etapa 3)

1. Escolha uma foto em **plano médio** (da cintura ou do peito para cima), com **fundo neutro** ou levemente desfocado e **luz natural** (perto de uma janela, sem flash).
2. Prefira fotos com o rosto centralizado e um pouco de espaço acima da cabeça, pois o card do Sobre recorta a imagem.
3. Converta no Squoosh para WebP, qualidade 80, lado maior com no máximo **1200 px**.
4. Salve como `profile.webp` em `src/assets/img/`.

### 3.2 PlantGuard (Etapa 5)

**Foto da montagem**
1. Fotografe o circuito montado, de cima e com boa luz, de modo que Arduino, sensores, display e relé fiquem visíveis. Tire 3 ou 4 fotos e escolha a mais nítida.
2. Converta para WebP com largura de até 1600 px e salve como `plantguard-montagem.webp`. Use uma cópia como `plantguard-cover.webp` se não quiser uma foto separada para a capa.

**Diagrama de blocos**
1. Abra [app.diagrams.net](https://app.diagrams.net) (gratuito, funciona no navegador).
2. Desenhe um bloco central "Arduino". Ligue a ele, à esquerda, as **entradas**: sensor de umidade HD-38 e sensor de temperatura DS18B20. À direita, as **saídas**: display LCD 16x2 I2C, LED RGB, relé (que liga o sistema de irrigação) e módulo Bluetooth (que conversa com o app).
3. Use as cores do site para combinar: fundo `#1E1E2E`, blocos `#262638`, setas e bordas em âmbar `#FF9F1C` e texto `#E4E1D8`.
4. Exporte em **Arquivo > Exportar como > PNG**, com fundo transparente e escala de 200%, converta para WebP e salve como `plantguard-diagrama.webp`.

### 3.3 WeekndCar (Etapa 5)

1. Rode o projeto localmente (`npm start` na pasta dele) ou abra a versão publicada.
2. Capture 3 telas com dados de exemplo: **página inicial**, **catálogo de carros** e, se tiver, o **fluxo de aluguel**. Salve como `weekndcar-home.webp` e `weekndcar-catalogo.webp`; a capa (`weekndcar-cover.webp`) pode ser uma cópia da página inicial.
3. Para a UML, abra o diagrama mais legível (casos de uso ou classes), recorte só a parte principal e salve como `weekndcar-uml.webp`. Confira se o texto continua legível ao ampliar.

### 3.4 Portfólio v1 (Etapa 5)

1. Abra [gabrielcarvalhosoa.github.io](https://gabrielcarvalhosoa.github.io) em janela de ~1440 px.
2. Capture a página inicial no **tema escuro** e depois no **tema claro**. Salve como `portfolio-v1-dark.webp` e `portfolio-v1-light.webp`. Use uma cópia da versão escura como `portfolio-v1-cover.webp`.

### 3.5 MediFind (Etapa 5)

**Capturas de tela: já feitas.** Aproveitei as imagens da documentação do próprio projeto (login, agenda do médico e avaliação pós-consulta), já convertidas para WebP, e elas estão neste pacote. Escolhi capturas que não mostram nomes de colegas.

**Vídeo de pitch (pendente).** O arquivo original tem cerca de **222 MB**, e o GitHub não aceita arquivos acima de 100 MB, além de deixar o site pesado. Por isso o vídeo não vai dentro do repositório. Faça assim:

1. Acesse [studio.youtube.com](https://studio.youtube.com) e clique em **Criar > Enviar vídeos**.
2. Envie o `Video_MediFind.mp4`. Em **Visibilidade**, escolha **Não listado**: só quem tem o link assiste, e ele não aparece em buscas.
3. Copie o link do vídeo e me envie. Ele entra no campo `links.video` do MediFind e aparece como o botão "Assistir ao vídeo de pitch".

**Alternativa (se preferir hospedar no site):** instale o FFmpeg (`winget install Gyan.FFmpeg`) e comprima:

```powershell
ffmpeg -i Video_MediFind.mp4 -vf scale=1280:-2 -c:v libx264 -crf 28 -preset slow -c:a aac -b:a 96k -movflags +faststart medifind-pitch.mp4
```

Mesmo assim o arquivo tende a ficar em dezenas de MB, por isso recomendo o YouTube.

**Link da demonstração:** o site já está no ar no Render. Como o plano gratuito hiberna, o primeiro acesso pode levar até 1 minuto, e o aviso sobre isso já está previsto no modal do projeto.

**Repositório:** é privado, então o modal mostrará "Repositório privado (projeto acadêmico)" em vez de um link.

**Texto "Minha contribuição":** é o único conteúdo que só você pode escrever. Conte em 2 ou 3 frases quais telas, funcionalidades ou tarefas foram suas no MediFind (por exemplo, quais módulos você implementou). Recrutadores valorizam muito saber o que você fez dentro de um projeto em equipe.

### 3.6 Currículos em PDF (Etapa 4)

1. Atualize o currículo no Word ou Google Docs, com as informações iguais às do site (nome "Gabriel Carvalho Soares", graduação na PUC Minas 2026–2029, inglês como Professional Working, projetos PlantGuard, WeekndCar, MediFind e Portfólio).
2. Faça **duas versões**: uma em português e uma em inglês. Mantenha em 1 página, se possível.
3. Exporte em **Arquivo > Fazer download > PDF**.
4. Nomeie exatamente como abaixo e copie para a pasta `public/cv/` (crie a pasta `cv` dentro de `public` se ela não existir):
   - `Gabriel-Carvalho-Soares-CV-pt.pdf`
   - `Gabriel-Carvalho-Soares-CV-en.pdf`

### 3.7 Chave do Web3Forms (Etapa 6)

O formulário de contato precisa de uma chave para enviar as mensagens ao seu e-mail.

1. Acesse [web3forms.com](https://web3forms.com) e clique em **Create your Access Key**.
2. Informe o e-mail que vai receber as mensagens (`gabrielcarvalhosoa@gmail.com`). A chave chega por e-mail.
3. Na raiz do projeto, crie um arquivo chamado `.env` com esta linha (trocando pelo valor recebido):

```
VITE_WEB3FORMS_KEY=cole_a_chave_aqui
```

4. O `.env` já está no `.gitignore`, então **não sobe para o GitHub**. Na Etapa 9, a mesma chave será cadastrada como variável de ambiente na Vercel.
5. Não precisa me enviar a chave. Ela é pública por natureza (fica no navegador de quem envia o formulário), mas não há motivo para divulgá-la.

## 4. Checklist rápido

- [ ] Foto pessoal convertida e salva (Etapa 3)
- [ ] Currículos PT e EN em `public/cv/` (Etapa 4)
- [ ] Fotos e diagrama do PlantGuard (Etapa 5)
- [ ] Capturas e UML do WeekndCar (Etapa 5)
- [ ] Capturas do Portfólio v1 (Etapa 5)
- [ ] Vídeo do MediFind no YouTube e texto "Minha contribuição" (Etapa 5)
- [ ] Chave do Web3Forms no `.env` (Etapa 6)
