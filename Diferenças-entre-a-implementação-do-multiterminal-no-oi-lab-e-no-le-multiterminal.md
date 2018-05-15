Nesta página, gostaríamos de elencar algumas modificações feitas na implementação do multiterminal no oi-lab em comparação com a implementação original do C3SL no pacote le-multiterminal. Alguns arquivos foram renomeados, mas não é difícil fazer as devidas correspondências.
* As regras do udev para definir os dispositivos-mestre dos terminais foram radicalmente modificadas. Agora as regras estão centradas na própria placa de vídeo TN-502, em vez dos hubs USB. As principais vantagens desta nova abordagem são estas:
  * Não é mais necessário remover o hub USB associado ao vídeo on-board para configurar o multiterminal.
  * O terminal não cai se o hub correspondente for removido ou estiver com mau contato.
  * **Observação**: o funcionamento destas novas regras depende da disponibilidade do módulo do kernel `sm501.ko`. Dentre as principais distribuições Linux, apenas o Ubuntu e seus derivados distribuem este módulo por padrão. Em outras distribuições, este módulo deve ser compilado e instalado manualmente.
* Os programas `seat-parent-window` e `write-message` foram reescritos utilizando a biblioteca XCB no lugar da Xlib.
* Eliminada a necessidade de verificar o arquivo `/etc/le-multiterminal/configurado` para saber se o multiterminal foi configurado. Em vez disso, verifica-se a existência de arquivos de associação de dispositivos entre terminais, criados pelo próprio systemd-logind (arquivos do tipo `/etc/udev/rules.d/72-seat-*.rules`).
* Eliminado o script `/usr/sbin/multiterminal`. Em vez disso, o serviço `le-multiterminal.service` executa diretamente o script `/usr/sbin/multiseat-controller` sob uma condição do tipo `ConditionPathExistsGlob=!/etc/udev/rules.d/72-seat-*.rules`.
* No script `/usr/sbin/multiseat-controller`, não se executam mais diretamente os processos do Xorg necessários para carregar os `seat-parent-window`s. Em vez disso, a execução destes servidores Xorg é feita por meio de serviços do systemd ativados por socket.
  * **A fazer**: providenciar serviços do systemd para executar os `seat-parent-window`s quando os serviços do Xorg correspondentes estiverem prontos, garantindo assim a ordem de execução. Com isto, elimina-se a necessidade de fazer a rotina de verificação de disponibilidade do Xorg diretamente no script antes de executar o `seat-parent-window`.
* No script `/usr/sbin/multiseat-controller`, foi eliminada a necessidade de se executar o Xephyr em cima de cada saída de vídeo da placa TN-502 para carregar o `seat-parent-window` correpondente. Em vez disso, executa-se o `seat-parent-window` diretamente em cima do Xorg de fundo, com a devida geometria (tamanho e posição).
* No script `/usr/sbin/multiseat-controller`, foi eliminada a necessidade de se associar explicitamente um hub/teclado/mouse ao terminal primário (associado ao vídeo on-board), uma vez que todo dispositivo não explicitamente associado a um terminal secundário é automaticamente associado ao terminal primário, por padrão.
  * Consequentemente, o script termina silenciosamente caso haja apenas um teclado conectado ao computador, ou caso não haja uma placa de vídeo TN-502 conectada à placa-mãe.
* No script `/usr/sbin/multiseat-controller`, foi adicionado suporte até duas placas TN-502, viabilizando a sua utilização nos computadores do ProInfo Rural - pregão 68/2009 (2º lote).
* Eliminada a necessidade de reiniciar o computador ao final do processo de configuração do multiterminal. Em vez disso, simplesmente recarregam-se as regras do udev e se interrompem os processos iniciados pelo script `/usr/sbin/multiseat-controller`, deixando o sistema seguir o seu curso até a execução do serviço do LightDM.
* **Opcional**: em vez de tornar o serviço `le-multiterminal.service` instalável, nós simplesmente introduzimos um drop-in para o serviço do LightDM, declarando o `le-multiterminal.service` como dependência fraca. Exemplo de drop-in `/lib/systemd/system/display-manager.service.d/le-multiterminal.conf`:
```
[Unit]
Wants=le-multiterminal.service
After=le-multiterminal.service
```
Isto permite facilmente reconfigurar o muliterminal com o comando `sudo loginctl flush-devices && sudo systemctl restart lightdm`.