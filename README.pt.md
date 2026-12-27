# Radar Labels

As etiquetas dos aviões com uma letra fácil de ler.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Radar-Labels-Manual-PT.pdf)

![Radar Labels](images/radar-labels.png)

## Instalar e usar, em resumo

1. Descarrega [`Radar-Labels-Setup.exe`](download/Radar-Labels-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Radar-Labels.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. Liga o plugin e fecha e abre o EuroScope uma vez.

## Introdução

### O que é

O **Radar Labels** muda a letra das etiquetas do EuroScope para uma letra de radar: direita, fina e com o zero sem traço. Também põe um quadrado pequeno no lugar do ponto seguinte quando o avião vai para um sítio sem nome.

### Para que serve

- Ler melhor as etiquetas.
- Ver logo que aviões vão com uma proa dada.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Radar-Labels-Setup.exe`](download/Radar-Labels-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Radar-Labels.zip`](download/Radar-Labels.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Radar-Labels.dll`](download/Radar-Labels.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Radar-Labels-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Radar-Labels.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Radar-Labels.dll**.
3. Clica em **Radar Labels** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Radar-Labels.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Radar Labels**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### As etiquetas no radar

![As etiquetas no radar](images/radar-labels-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Primeira linha: indicativo e tipo. Segunda: nível, seta, nível autorizado, velocidade e ponto seguinte. Terceira: velocidade indicada em dezenas. |
| **2** | Símbolo do avião, com o rasto e o vetor de velocidade. |
| **3** | Verde: coordenado contigo. Branco: teu. |

### O quadrado pequeno

![O quadrado pequeno](images/label-square-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Um quadrado com outro dentro, no sítio do ponto seguinte: o avião vai para uma coordenada, sem ponto com nome. |
| **2** | A proa que lhe deste. |

### Quando aparece o quadrado

| O que se vê | Significado |
|---|---|
| Com uma proa dada | Fica até tirares a proa ou dares um direto. |
| Depois de um direto | Aparece 5 segundos e depois mostra o nome do ponto. |
| Rota com coordenadas | Aparece quando o ponto seguinte é uma coordenada, como 37N008W. |

## Passo a passo

### Usar

1. Liga o plugin e fecha e abre o EuroScope uma vez.
2. As etiquetas mudam sozinhas. Não há nada para configurar.
3. Dá uma proa a um avião: no fim da segunda linha aparece o quadrado.

> [!NOTE]
> O quadrado aparece nas etiquetas do TopSky. Os ficheiros do EuroScope não são mexidos: sem o plugin volta tudo ao que era.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Radar-Labels/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Radar-Labels
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
