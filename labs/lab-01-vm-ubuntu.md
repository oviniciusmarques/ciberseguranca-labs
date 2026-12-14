# Lab 01 — Máquina virtual Ubuntu no VirtualBox

**Data:** 14/12/2026
**Objetivo:** montar meu laboratório de estudos de cibersegurança: um Ubuntu rodando dentro do meu computador, isolado do sistema principal, com um ponto de restauração para eu poder testar sem medo de quebrar nada.

## O que eu montei

- **VirtualBox** como programa de virtualização (gratuito).
- **Ubuntu Desktop 26.04.1 LTS** instalado numa máquina virtual chamada `Ubuntu Lab`.
- Rede pelo **cabo virtual**: a VM não enxerga o Wi-Fi do computador, ela usa a internet dele por uma placa de rede virtual.
- Instalação padrão, sem criptografia de disco (é uma máquina de estudos).
- Resolução ajustada para 1360×768, confortável no meu monitor.
- Usuário simples e discreto, sem nome completo.

## Problemas que encontrei (e como resolvi)

1. **Instalação automática falhou** ("autoinstall"): recriei a VM marcando **"Pular instalação autônoma"** (*Skip Unattended Installation*) e fiz a instalação manual, tela por tela.
2. **Tela preta no instalador**: o problema era o controlador gráfico da VM. Troquei para **VBoxSVGA**, com 128 MB de memória de vídeo e aceleração 3D desmarcada, e o instalador abriu.
3. **"Não detectou Wi-Fi"**: normal numa VM. Escolhi a rede cabeada, que é o cabo virtual criado pelo VirtualBox.
4. **Achei que tinha instalado, mas era o modo de teste**: o ícone "Install Ubuntu" na área de trabalho denunciava. Instalei de verdade por ele, e aí sim criei meu usuário e senha.
5. **CD dos adicionais para convidados não montava onde eu esperava**: achei o caminho certo com `lsblk` — ele estava em `/run/media/<usuario>/VBox_GAs_7.2.22` — e rodei o instalador de lá.

## Verificação no terminal

Com o Ubuntu instalado, abri o terminal (Ctrl + Alt + T) e rodei:

```bash
whoami   # mostra meu usuário
pwd      # mostra em que pasta estou
ls       # lista os arquivos da pasta
uname -a # mostra a versão do sistema/kernel
lsblk    # mostra os discos e onde cada um está montado
```

## Snapshot: meu ponto de volta

Depois de instalar e atualizar o sistema, desliguei a VM e criei o snapshot **`sistema-limpo`** no VirtualBox. Se algum laboratório bagunçar o Ubuntu, restauro esse snapshot e volto ao sistema limpo em segundos, sem reinstalar.

## O que aprendi

- Uma VM é um computador dentro do computador: posso quebrar o sistema dela sem tocar no meu sistema principal.
- Snapshot é um "save game" da máquina virtual.
- Erro na instalação nem sempre é erro meu: às vezes é uma configuração (como o controlador gráfico) que precisa de ajuste.
- Ler a saída dos comandos (`lsblk`, `ls`) mostra onde as coisas realmente estão, em vez de chutar caminhos.

## Próximo passo

Fundamentos de Linux no terminal: navegar por pastas, criar e editar arquivos, entender permissões — sempre dentro da VM, com snapshot antes de testar algo arriscado.

> Todos os laboratórios deste repositório são feitos na minha própria máquina virtual, em ambiente de estudos autorizado.
