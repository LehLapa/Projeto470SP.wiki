# Desenvolvimento Fase: Avenida Paulista

Nessa wiki iremos abordar como foi realizada toda a produção da cena, dentre: mecâncias, funcionalidades, movimentações e etc. Criado na Game Engine Unity, o jogador deverá fugir do policial e desviar dos carros, enquanto completa sua missão de pichar os pontos da Avenida Paulista. (Lembrando que todas as mecânicas estão funcionando, não foi aplicado as modelagens corretas dos personagens até o momento).

# Integrantes

- **Aluno**: Carlos Alarcon

- **Aluna**: Fernanda Viana

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: 2023.2.11f1

# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive: [Acesso ao Jogo](https://drive.google.com/file/d/1x1NvELIOoOHAzldx_LJjKMo654Q_4MCf/view?usp=drivesdk)

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados

# Efeitos Sonoros Utilizados

# Desenvolvimento

# Câmera

# Personagem

# Policial 

Para o Script, esse código faz com que o policial siga o personagem usando o sistema de navegação NavMeshAgent.

>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;
>        using UnityEngine.AI;
>        using UnityEngine.SceneManagement;
>           
>           
>        public class MoverPolicia : MonoBehaviour // Define uma nova classe chamada MoverPolicia, que herda de MonoBehaviour, permitindo que essa classe seja usada como um componente em objetos da Unity.
>        {
>           
>           public Transform posicaoPlayer; // Cria uma variável pública posicaoPlayer para armazenar a posição do jogador.
>           
>           
>            private NavMeshAgent agent; // Declara uma variável privada agent do tipo NavMeshAgent, que será usada para mover o objeto da polícia automaticamente.
>            public float distanciaParar = 2.5f; // Cria uma variável pública distanciaParar que define a distância mínima que a polícia pode se aproximar do jogador antes de parar. O valor padrão é 2,5 unidades.
>           
>            public Movimento movePerso; // Cria uma variável pública movePerso para armazenar um script de movimento
>           
>            public GameObject somAlgema; // Cria uma variável pública somAlgema para armazenar o objeto de som das algemas. Isso será usado para tocar o som quando o jogador for pego.
>           
>            private bool trocarCena = false; // Cria uma variável booleana privada trocarCena, inicialmente definida como false.
>            private float tempoTrocarCena = 0f; // Cria uma variável privada tempoTrocarCena, inicializada com 0. Isso será usado para controlar o tempo até a cena ser trocada.
>           
>           void Start()
>            {
>                agent = GetComponent<NavMeshAgent>(); // Dentro do método Start, a variável agent é inicializada pegando o componente NavMeshAgent do objeto. Isso permite que o script controle o movimento da polícia.
>                agent.stoppingDistance = distanciaParar; // Define a distância mínima de parada do NavMeshAgent para o valor de distanciaParar. Isso impede que a polícia se aproxime muito do jogador.
>            }
>           
>            void Update()
>            {
>           
>               agent.SetDestination(posicaoPlayer.position); // Diz ao NavMeshAgent para seguir o jogador, indo em direção à posição armazenada em posicaoPlayer.
>           
>               if(trocarCena){ // Verifica se a variável trocarCena é true. Se for, o código dentro do bloco if será executado.
>                   somAlgema.SetActive(true); // Ativa o som das algemas
>                   movePerso.sendoPreso = true; // Define a variável sendoPreso dentro do script movePerso como true, indicando que o jogador foi preso.
>                   tempoTrocarCena += 1 * Time.deltaTime; // Incrementa o valor de tempoTrocarCena a cada frame, com base no tempo que passou desde o último frame (Time.deltaTime).
>                   if(tempoTrocarCena >= 5 && tempoTrocarCena <= 6){ // Verifica se tempoTrocarCena está entre 5 e 6 segundos. Se estiver, o código dentro deste if será executado.
>                       SceneManager.LoadScene("telaPerdeu"); // Carrega uma nova cena chamada "telaPerdeu".
>                   }
>               }
>           }
>           
>           void OnCollisionEnter(Collision collider) // Um método chamado automaticamente quando o objeto colide com outro objeto.
>           {
>               if(collider.gameObject.CompareTag("Player")){ // Verifica se o objeto com o qual o NavMeshAgent colidiu tem a tag "Player". Se for verdade, o código dentro do bloco if será executado.
>                   trocarCena = true; // Define a variável trocarCena como true, o que fará com que a lógica de troca de cena seja iniciada no próximo frame.
>               }
>           }
>           
>           


# Movimento do carro
De maneira geral, este código faz com que o carro se mova no eixo Z, e se destrói quando move para além de uma certa posição do eixo X, que é aonde acaba a cena.

>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;
>           
>           
>        public class MoverCarro : MonoBehaviour // Define uma nova classe chamada MoverCarro, que herda de MonoBehaviour, permitindo que essa classe seja usada como um componente em objetos da Unity.
>       {
>           private float veloCarro = 0f; // Cria uma variável privada chamada veloCarro do tipo float (número decimal), e a inicializa com o valor 0. Ela vai armazenar a velocidade do carro.
>           
>           
>        // Start is called before the first frame update
>        void Start() // Esse método é chamado automaticamente uma vez quando o jogo começa
>        {
>        }
>           
>        // Update is called once per frame
>        void Update() // Esse método é chamado automaticamente a cada frame. Movimento do carro acontece
>        {
>           
>            veloCarro = 50 * Time.deltaTime; // Calcula a velocidade do carro, multiplicando o valor 50 pelo tempo que passou desde o último frame.
>            Vector3 carroAndando = new Vector3(0f, 0f, veloCarro); // Cria um novo vetor (Vector3) chamado carroAndando, que define o movimento do carro.
>            transform.Translate(carroAndando); // Move o objeto (neste caso, o carro) usando o vetor carroAndando definido antes. Isso faz o carro se mover na direção especificada (ao longo do eixo Z).
>           
>            if (transform.position.x > 1f) // Verifica se a posição do carro no eixo X é maior que 1 unidade. Se for, a condição dentro do if será executada.
>            {
>                Destroy(gameObject); // Se a condição do if for verdadeira, o objeto do jogo (carro) será destruído.
>            }
>         }
>      }


# Pichação (Habilidade)


# Criação: Gerandos Carros na cena

# Mudança de cena: Voltar Fase

# Implementação do Scroll 

