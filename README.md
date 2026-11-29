<h1 align="center">Tópicos Especiais II - UDESC</h1>

<div align="center">
  <i>Projeto de extensão · Desenho de formas geométricas com ROS 1 e Turtlesim</i>
  <br><br>
  <a href="https://github.com/mateusadada/tes2-udesc/stargazers"><img src="https://img.shields.io/github/stars/mateusadada/tes2-udesc" alt="Estrelas"></a>
  <a href="https://github.com/mateusadada/tes2-udesc/forks"><img src="https://img.shields.io/github/forks/mateusadada/tes2-udesc" alt="Forks"></a>
  <a href="https://github.com/mateusadada/tes2-udesc/pulls"><img src="https://img.shields.io/github/issues-pr/mateusadada/tes2-udesc" alt="Pull requests"></a>
  <a href="https://github.com/mateusadada/tes2-udesc/issues"><img src="https://img.shields.io/github/issues/mateusadada/tes2-udesc" alt="Issues"></a>
</div>

## 🐢 Sobre o projeto

Neste projeto, usamos Python e ROS 1 para fazer a tartaruga do Turtlesim desenhar um **triângulo**, um **quadrado** e uma **estrela de cinco pontas**. Quem executa o programa escolhe a figura pelo terminal e acompanha o desenho na janela do simulador.

Desenvolvemos esta atividade de extensão na disciplina de **Tópicos Especiais II**, do 8º semestre do Bacharelado em Sistemas de Informação da Universidade do Estado de Santa Catarina (UDESC), no CEPLAN, em São Bento do Sul.

[🎥 Assistir à demonstração no YouTube](https://www.youtube.com/watch?v=4nYAMmTL_mM) · [💻 Acessar o código em Python](./ROS_turtle_desafio_formas_ViniciusEBeuther.py)

## ⚙️ Como funciona

O programa representa cada figura como uma sequência de vértices. Para chegar ao próximo vértice, o controlador lê a posição e a orientação da tartaruga pelo tópico `/turtle1/pose` e envia os comandos de movimento pelo tópico `/turtle1/cmd_vel`.

Usamos **controle proporcional (P)** tanto para o giro quanto para o avanço. Primeiro, a tartaruga gira para apontar na direção do próximo vértice. Quando está alinhada, começa a avançar e reduz a velocidade à medida que se aproxima do ponto. Ao chegar, repete o processo para o vértice seguinte. É isso que permite fazer os cantos do quadrado e mudar de direção nas pontas da estrela.

## 🏭 Aplicação na vida real

Imagine um robô móvel que transporta caixas dentro de uma fábrica. Para sair do estoque e chegar a uma estação de montagem, ele pode seguir uma sequência de pontos ao longo dos corredores. Em uma curva, precisa ajustar a direção. Ao se aproximar da estação, precisa reduzir a velocidade para parar no local de entrega.

É a mesma ideia que exploramos no Turtlesim: cada vértice da figura funciona como um ponto do percurso. Na simulação, a tartaruga recebe sua posição diretamente do ROS. Em uma fábrica, o robô precisa estimar essa posição com sensores e também detectar pessoas ou obstáculos antes de continuar.

## ▶️ Como executar

As instruções abaixo consideram **ROS 1 Noetic**, **Python 3**, **Git**, **Catkin** e **Turtlesim** instalados. Use terminais Bash em um ambiente com interface gráfica para visualizar a tartaruga.

### 1. Preparar o projeto

Execute esta etapa uma vez. Os comandos baixam o repositório e criam um pacote ROS chamado `tes2_formas` em um workspace próprio para a atividade:

```bash
source /opt/ros/noetic/setup.bash

mkdir -p ~/tes2_ws/src
cd ~/tes2_ws
git clone https://github.com/mateusadada/tes2-udesc.git

cd ~/tes2_ws/src
catkin_create_pkg tes2_formas rospy geometry_msgs turtlesim
mkdir -p tes2_formas/scripts tes2_formas/launch

cp ~/tes2_ws/tes2-udesc/ROS_turtle_desafio_formas_ViniciusEBeuther.py \
   tes2_formas/scripts/formas.py
chmod +x tes2_formas/scripts/formas.py
```

Crie o arquivo `simulador.launch`, que será usado para abrir o Turtlesim:

```bash
cat > ~/tes2_ws/src/tes2_formas/launch/simulador.launch <<'EOF'
<launch>
  <node pkg="turtlesim" type="turtlesim_node" name="turtlesim" output="screen"/>
</launch>
EOF
```

Compile o workspace:

```bash
cd ~/tes2_ws
catkin_make
```

### 2. Iniciar a simulação

Escolha **uma** das opções abaixo. Em **cada terminal novo**, carregue primeiro o ambiente do projeto:

```bash
source ~/tes2_ws/devel/setup.bash
```

#### Opção A — usando `rosrun`

Abra três terminais e execute os comandos na ordem indicada:

| Terminal | Comando | O que ele faz |
|---|---|---|
| 1 | `roscore` | Inicia o ROS. |
| 2 | `rosrun turtlesim turtlesim_node` | Abre a janela do Turtlesim. |
| 3 | `rosrun tes2_formas formas.py` | Inicia o controlador e mostra o menu de figuras. |

#### Opção B — usando `roslaunch`

Abra dois terminais. O `roslaunch` inicia o ROS e abre o simulador com o arquivo criado na etapa 1. O controlador fica em um terminal separado para você poder digitar a figura desejada.

| Terminal | Comando | O que ele faz |
|---|---|---|
| 1 | `roslaunch tes2_formas simulador.launch` | Inicia o ROS e abre o Turtlesim. |
| 2 | `rosrun tes2_formas formas.py` | Mostra o menu de figuras. |

### 3. Escolher uma figura

No terminal do controlador, digite `1` para **triângulo**, `2` para **quadrado** ou `3` para **estrela** e pressione **Enter**. Quando aparecer `Forma concluida!`, você pode escolher outra figura. Para sair do menu, digite `0`. Encerre os demais terminais com `Ctrl+C`.

## 👥 Estudantes

- Mateus Adada
- Vinicius Eduardo Beuter
- Lucas Kauan Fendrich Francisco

<hr>
<p align="center">Desenvolvido com ❤️ no Brasil 🇧🇷</p>
