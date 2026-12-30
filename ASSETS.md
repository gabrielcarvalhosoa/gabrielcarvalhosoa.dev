# Ativos do portfólio — lista de pendências

Pastas de destino dentro do projeto Vite: `public/` (arquivos servidos como estão) e `src/assets/` (processados pelo build).
Até receber cada arquivo, o site usa um placeholder em grafite/âmbar com o mesmo tamanho.

| Ativo | Especificação | Destino | Necessário na etapa |
|---|---|---|---|
| Foto pessoal | Retrato em plano médio, fundo neutro ou levemente desfocado, luz natural; lado maior ≥ 1200 px | `src/assets/img/profile.webp` | 3 |
| PlantGuard: foto da montagem | Foto real do circuito (≥ 1600 px de largura) | `src/assets/img/projects/plantguard-montagem.webp` | 5 |
| PlantGuard: diagrama de blocos | PNG ou SVG com fundo transparente ou neutro | `src/assets/img/projects/plantguard-diagrama.webp` | 5 |
| WeekndCar: prints | Home, catálogo e fluxo de aluguel (≥ 1600 px de largura) | `src/assets/img/projects/weekndcar-*.webp` | 5 |
| WeekndCar: recorte UML | Um diagrama legível (caso de uso ou classes) | `src/assets/img/projects/weekndcar-uml.webp` | 5 |
| Portfólio v1: prints | Home nos temas escuro e claro | `src/assets/img/projects/portfolio-v1-*.webp` | 5 |
| Currículo em português | PDF | `public/cv/Gabriel-Carvalho-Soares-CV-pt.pdf` | 4 |
| Currículo em inglês | PDF | `public/cv/Gabriel-Carvalho-Soares-CV-en.pdf` | 4 |
| Chave de acesso do Web3Forms | Cadastro gratuito com o e-mail de contato | variável de ambiente `VITE_WEB3FORMS_KEY` | 6 |
| Datas dos eventos | GitHub Copilot Dev Days e AWS Cloud Clubs | `timeline.json` | 4 |

Eu produzo: favicon, imagem Open Graph (1200×630), página 404 e os placeholders.
