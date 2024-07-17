## Visão geral dos arquivos no diretório `Entity`:

1. **Entity.js**: Provavelmente contém a definição da classe principal `Entity`, que serve como base para todos os outros tipos de entidades no jogo. Esta classe pode gerenciar propriedades comuns a todas as entidades, como posição, estado e comportamento básico.

2. **EntityAction.js**: Este arquivo deve lidar com as ações que uma entidade pode realizar, como ataques, interações ou movimentos especiais. Pode definir métodos e estados relacionados às ações das entidades.

3. **EntityAnimations.js**: Contém lógica para gerenciar animações de entidades. Pode incluir funções para carregar, iniciar, parar e atualizar animações baseadas em estados ou eventos.

4. **EntityAttachments.js**: Provavelmente gerencia objetos ou efeitos que podem ser anexados a uma entidade, como equipamentos, acessórios ou efeitos visuais.

5. **EntityAura.js**: Deve lidar com auras que podem ser aplicadas a entidades, como efeitos de buff/debuff que afetam a entidade ou outras entidades próximas.

6. **EntityCast.js**: Este arquivo deve gerenciar o comportamento de lançamento de habilidades ou feitiços pelas entidades, incluindo tempo de conjuração, efeitos e interações com outras entidades.

7. **EntityDialog.js**: Provavelmente contém lógica para gerenciar diálogos entre entidades, como NPCs e jogadores, incluindo a exibição de mensagens e opções de resposta.

8. **EntityDisplay.js**: Pode gerenciar aspectos visuais das entidades, como sprites, modelos e outros elementos gráficos que representam a entidade na tela.

9. **EntityDropEffect.js**: Provavelmente trata dos efeitos visuais e comportamentais quando uma entidade solta itens ou recompensas no chão.

10. **EntityEmblem.js**: Este arquivo deve lidar com emblemas ou símbolos associados às entidades, possivelmente para fins de identificação de guildas ou grupos.

11. **EntityLife.js**: Provavelmente gerencia aspectos de vida e morte das entidades, incluindo pontos de vida, regeneração, morte e respawn.

12. **EntityRender.js**: Este arquivo deve conter lógica específica para renderização de entidades, incluindo preparação e atualização de suas representações visuais na tela.

13. **EntityRoom.js**: Pode lidar com a presença e interação de entidades em diferentes salas ou áreas do jogo, possivelmente gerenciando a visibilidade e atualizações de estado.

14. **EntitySound.js**: Provavelmente gerencia os efeitos sonoros associados às entidades, como passos, ataques, ou outras ações.

15. **EntityState.js**: Este arquivo deve lidar com os diferentes estados das entidades, como idle, walking, attacking, etc., e as transições entre esses estados.

16. **EntityView.js**: Pode gerenciar a lógica relacionada à visão ou percepção das entidades, como campo de visão e detecção de outras entidades.

17. **EntityWalk.js**: Provavelmente contém lógica específica para o movimento das entidades, como algoritmos de caminhada, pathfinding e controle de velocidade.
Lida principalmente com o movimento das entidades, incluindo lógica para andar em terrenos não caminháveis e cálculo de posições de overshoot. Ele também define a estrutura WalkStructure e várias funções relacionadas ao movimento.


Se precisar de uma análise mais detalhada de algum arquivo específico ou quiser ver o código de um desses arquivos, é só me avisar!