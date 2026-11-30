# Entregas — Case Stone × Inteli Academy

Repositório centralizado com as entregas do **Case Stone**, realizado de **26 de outubro a 25 de novembro de 2026** em parceria entre o **Inteli Academy** e a **Stone**.

## Sobre o projeto

O case propôs a construção de um **agente que mapeia o conteúdo de maior engajamento voltado a micro e pequenos empreendedores (MPEs)** e transforma esse conhecimento em recomendações e criativos para a Stone, com foco no **@impulsostone**. A partir de publicações públicas do Instagram e do YouTube Shorts, cada solução ranqueia os posts por engajamento normalizado ((curtidas + comentários) ÷ seguidores), categoriza os de maior desempenho com uma rubrica fixa (tipo de post, formato, tema, gancho, chamada para ação e perfil do criador) e gera um playbook de conteúdo, sempre ligado a publicações reais. O fluxo é exposto como função Python e servidor MCP.

## Estrutura do repositório

Cada pasta corresponde a um participante e segue a estrutura abaixo:

```text
<nome_do_aluno>/
└── projeto/           → Conteúdo do repositório entregue pelo participante
```

Os vídeos de até 5 minutos informados no formulário de entrega estão relacionados na tabela abaixo.

## Participantes

| Aluno | Pasta | Repositório original | Demonstração |
|---|---|---|---|
| Cauan da Rocha Martins | `cauan_da_rocha_martins/` | [GitHub](https://github.com/cauanr935-cmd/projeot-stone) | [YouTube](https://youtu.be/XYNCfAtXJtg) |
| Eduardo Hirohito Izawa Maciel | `eduardo_hirohito_izawa_maciel/` | [GitHub](https://github.com/Eduzin1504/case-stone) | [Google Drive](https://drive.google.com/drive/folders/12bjl5KBv8acbJM-opTry8s4sWNfj-ofW?usp=sharing) |
| Gabriel Simões Marques | `gabriel_simoes_marques/` | [GitHub](https://github.com/Gabriel-Marques-tech/Stone-Content-Guide) | [YouTube](https://youtu.be/rhslZoiQTMY) |
| José Henrique Sant'Ana Arruda | `jose_henrique_sant_ana_arruda/` | [GitHub](https://github.com/Henriquerssx/Case-Stone) | [Google Drive](https://drive.google.com/file/d/1fGWYwZnRgNZ_NWzCn-8BgDMne_livdjF/view?usp=sharing) |
| Júlia Amanda Gregate de Araujo | `julia_gregate/` | [GitHub](https://github.com/Jgregate/projeto-stone) | [YouTube](https://www.youtube.com/watch?v=wbaUUgALxIY) |
| Julia Khristina de Oliveira Silva Souza | `julia_khristina_de_oliveira_silva_souza/` | [GitHub](https://github.com/Julia-Khristina/Case_Stone) | [Google Drive](https://drive.google.com/drive/folders/1zIrVmtfzQ9OPWegSITvTc2dH43WVfS0R?usp=sharing) |
| Julia Soares | `julia_soares/` | [GitHub](https://github.com/juliasoares00/inteli_case) | Não informada |
| Lucas Cofcewicz Faria | `lucas_cofcewicz_faria/` | [GitHub](https://github.com/Lucas-Cofcewicz-Faria/Case_Stone) | [YouTube](https://youtu.be/hALAh2AtZXM) |
| Vinícius Corrêa Bonani | `vinicius_correa_bonani/` | [GitHub](https://github.com/viniciuscbonani/ProjetoStoneAI) | [YouTube](https://youtu.be/Lk5ABpRRzeM) |

## Como clonar

```bash
git clone https://github.com/inteliacademyclub/entregas-case-stone.git
```

As instruções de instalação e execução de cada solução, quando fornecidas pelo participante, estão no README de sua respectiva pasta `projeto/`.

## Observações

- Na pasta `lucas_cofcewicz_faria/projeto/`, o diretório `data/media/` (3.544 miniaturas dos posts coletados) foi compactado em `data/media.tar.gz`. Para restaurar, rode dentro de `data/`:

  ```bash
  tar xzf media.tar.gz
  ```

- A entrega de `julia_soares/` é composta por notebooks, planilhas e o playbook, sem README.
