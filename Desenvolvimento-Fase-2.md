# Desenvolvimento Fase: Avenida Paulista

Nessa wiki iremos abordar como foi realizada toda a produção da cena, dentre: mecâncias, funcionalidades, movimentações e etc. Criado na Game Engine Unity, o jogador deverá fugir do policial e desviar dos carros, enquanto completa sua missão de pichar os pontos da Avenida Paulista. (Lembrando que todas as mecânicas estão funcionando, não foi aplicado as modelagens corretas dos personagens até o momento).

# Integrantes

- **Aluno**: Carlos Alarcon

- **Aluna**: Fernanda Viana Marcelino

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay
O link a seguir, irá encaminha-lo para o Google Drive, ao qual possui a Gameplay Finalizada com personagem jogável, cenário, efeitos especiais/habilidade e efeitos sonoros.

Clique aqui para assistir à gameplay: [Gameplay Completa](https://drive.google.com/file/d/1Xf3Lhkjia2WZIIrJ8Sun_00cylTfULZA/view?usp=sharing)

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: 2023.2.11f1

# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive: [Acesso ao Jogo](https://drive.google.com/file/d/1x1NvELIOoOHAzldx_LJjKMo654Q_4MCf/view?usp=drivesdk)

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados
**Autoral**

A modelagem do MASP foi autoral, sendo realizada por Carlos Alarcon.

**Unity Assets Store**

![image](https://github.com/user-attachments/assets/9db375bc-f1fa-4884-9252-d46fff13a47d)

# Efeitos Sonoros Utilizados

**Link a seguir** irá redirecioná-lo para a plataforma Youtube. 

- [Cars in the Street - Sound Effect](https://www.youtube.com/watch?v=PplP0ERv_yc) (Audio Ambiente de carros)

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Handcuffs - Sound Effect](https://www.youtube.com/watch?v=2TBpxlnEv48) (Audio Algemas)

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Spray Paint Sound Effect](https://www.youtube.com/watch?v=o0OjLB2A0VQ) (Audio ao usar a habilidade)

# Desenvolvimento
A seguir, vamos abordar como foi todo o processo detalhado de desenvolvimento da cena representada abaixo.

![image](https://github.com/user-attachments/assets/f2d8b4d1-fa22-4282-8005-4d912ceb4653)

# Câmera

A câmera em nosso jogo foi elaborada para ser em terceira pessoa, fixa e com o ângulo de movimentação até em torno de 90º.  Nessa cena, a câmera para nosso jogador é muito importante, para se atentar aos carros que passam na rua e fazer as pichações nos prédios. 

## Representação na Cena

https://github.com/user-attachments/assets/1fe3955b-eb97-4bc7-8a78-17f7a476407f

## Script da Câmera

<img height="410" width="450" src="https://github.com/user-attachments/assets/09c20e9d-59b7-496b-9530-7174378c1978">
<img height="400" width="400" src="https://github.com/user-attachments/assets/756e4dd4-bd6c-43a6-b42f-318d49da3b7c">

O código controla a rotação da câmera verticalmente com base no movimento do mouse.

>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;

>        public class RotacaoCamera : MonoBehavior // criando uma classe chamada RotacaoCamera que herda de MonoBehaviour.
>        {
>        float rotacaoY = 0f; // Declara uma variável chamada rotacaoY do tipo float, que começa com o valor 0. 
>        // Start is called before the first frame update
>        void Start() // Ele é chamado uma vez quando o jogo começa
>            {
>            }

>        // Update is called once per frame
>        void Update() // Este método é chamado repetidamente, uma vez por frame
>            {
>        float mouseYInput = Input.GetAxis("Mouse Y"); // Aqui, estamos capturando a entrada do movimento do mouse no eixo Y e armazenando esse valor na variável mouseYInput.
>        rotacaoY += mouseYInput; // Adiciona o valor do movimento do mouse (mouseYInput) à variável rotacaoY.
>        rotacaoY = Math.Clamp (rotacaoY, -20, 20); // Limitamos o valor de rotacaoY para que não ultrapasse um certo limite.
>        transform.localEulerAngles = new Vector3(-rotacaoY, 90f, 0f); // rotação ao objeto ao qual o script está anexado. transform.localEulerAngles define a rotação em graus no espaço 3D. 
>             }
>        }


##


# Movimentação

Outro fator importante é a movimentação, utilizamos as teclas W, A, S, D.
- **Tecla W**: Pressione para mover o personagem para a frente.
- **Tecla A**: Pressione para mover o personagem para a esquerda.
- **Tecla S**: Pressione para mover o personagem para trás.
- **Tecla D**: Pressione para mover o personagem para a direita.

### Representação na Cena

https://github.com/user-attachments/assets/15938ce4-d9ab-4fd4-810d-5af6a1a33aae

## Script de Movimentação
O código a seguir controla o personagem e támbem utiliza algumas interações, como a detecção de colisões com os carros e a possibilidade de ser preso pelo policial.

>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;
>        using UnityEngine.SceneManagement;
     
>        public class Movimento : MonoBehaviour // Define uma nova classe chamada Movimento, que herda de MonoBehaviour, permitindo que essa classe seja usada como um componente em objetos da Unity.
>        {
>            private float velocidade = 25f; // Cria uma variável privada velocidade que define a velocidade de movimento do personagem.
>        
>            private Vector3 moveDirection = Vector3.zero; // Declara uma variável moveDirection do tipo Vector3, usada para armazenar a direção do movimento. Inicialmente, ela é definida como zero (sem movimento).
>            private CharacterController controller; // Declara uma variável privada controller do tipo CharacterController, que será usada para controlar o movimento do personagem.
>            private float veloRotacao = 2f; // Cria uma variável privada veloRotacao que define a velocidade de rotação do personagem.
>        
>            public bool sendoPreso = false; // Declara uma variável pública sendoPreso, usada para verificar se o personagem está preso. Inicialmente definida como false.

>            void Start()
>            {
>                Cursor.lockState = CursorLockMode.Locked; // Dentro do método Start, trava o cursor no centro da tela para que ele não saia da janela do jogo.
>                controller = GetComponent<CharacterController>(); // Inicializa a variável controller, obtendo o componente CharacterController do objeto. 
>            }

>            void Update()
>            {
>                if(!sendoPreso){ // Verifica se o personagem não está preso (sendoPreso é false). Se não estiver preso, o código dentro do bloco if será executado.
>                    moveDirection = new Vector3(Input.GetAxis("Vertical"), 0, -Input.GetAxis("Horizontal")) * velocidade; // Calcula a direção do movimento com base na entrada do jogador (teclas de movimento), ajustando a direção para a frente e para os lados, e multiplica pela velocidade.
>                    moveDirection = transform.TransformDirection(moveDirection); // Transforma a direção do movimento da coordenada local para a coordenada global, considerando a rotação do personagem.
>                }
>            controller.Move(moveDirection * Time.deltaTime); // Move o personagem na direção calculada (moveDirection), multiplicada pelo tempo entre os frames (Time.deltaTime).
>            
>            float mouseXinput = Input.GetAxis("Mouse X"); // Captura a entrada do mouse no eixo X (movimento horizontal) e armazena em mouseXinput.
>            
>            transform.Rotate(0f, mouseXinput * veloRotacao, 0f); // Rotaciona o personagem em torno do eixo Y (vertical), com base no movimento do mouse e na velocidade de rotação (veloRotacao).
>            
>            void OnCollisionEnter(Collision collider) // Define um método que é chamado automaticamente quando o personagem colide com outro objeto.
>            {
>                if(collider.gameObject.CompareTag("carroSpawn")){ // Verifica se o objeto colidido tem a tag "carroSpawn". Se sim, o código dentro do bloco if será executado.
>                    SceneManager.LoadScene("telaPerdeu"); // arrega uma nova cena chamada "telaPerdeu".
>                }
>            }
>            
>            }
>        }


##


# Policial 
A mecânica do policial é simples, na cena, deverá seguir e prender o jogador. 

### Representação na Cena

https://github.com/user-attachments/assets/7c8df9de-2bb2-41db-a5ea-0e3d0d5a1738

## Script do Policial
Para o Script, esse código faz com que o policial siga o personagem usando o sistema de navegação NavMeshAgent.

>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;
>        using UnityEngine.AI;
>        using UnityEngine.SceneManagement;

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

>           void Start()
>            {
>                agent = GetComponent<NavMeshAgent>(); // Dentro do método Start, a variável agent é inicializada pegando o componente NavMeshAgent do objeto. Isso permite que o script controle o movimento da polícia.
>                agent.stoppingDistance = distanciaParar; // Define a distância mínima de parada do NavMeshAgent para o valor de distanciaParar. Isso impede que a polícia se aproxime muito do jogador.
>            }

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


##


# Movimento do carro
Os carros fazem parte dos fatores dificuldades dessa cena, pois é preciso olhar para os dois lados antes de atravessar. Com uma velocidade constante, eles passam apenas em um sentido e de maneira aleatória.

### Representação na Cena

https://github.com/user-attachments/assets/eaca82ff-5c4f-4091-a0a2-99eba673bf5f

De maneira geral, este código faz com que o carro se mova no eixo Z, e se destrói quando move para além de uma certa posição do eixo X, que é aonde acaba a cena.

## Script Movimento do Carro
>        using System.Collections;
>        using System.Collections.Generic;
>        using UnityEngine;

>        public class MoverCarro : MonoBehaviour // Define uma nova classe chamada MoverCarro, que herda de MonoBehaviour, permitindo que essa classe seja usada como um componente em objetos da Unity.
>       {
>           private float veloCarro = 0f; // Cria uma variável privada chamada veloCarro do tipo float (número decimal), e a inicializa com o valor 0. Ela vai armazenar a velocidade do carro.
  
>        // Start is called before the first frame update
>        void Start() // Esse método é chamado automaticamente uma vez quando o jogo começa
>        {
>        }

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


##

# Pichação (Habilidade)

A habilidade de pichação será apresentada e de muita importância em todo o desenvolvimento, está definida para iniciar ao clicar com o botão Esquerdo do Mouse (0). Durante a fase, para alcançar a vitória, o jogador deverá completar 15 pichações espalhadas pelo cenário.
 
## Representação na Cena

https://github.com/user-attachments/assets/cbb7eb8a-ced6-44b2-9b6d-1a86a0b45b6a

## Script de Pichação

Este código permite que jogador realize pichações em prédios. Ele usa Raycasting para detectar onde o jogador está apontando na tela e se apontar para um prédio, permite que o jogador faça uma pichação. O número de pichações é contado e exibido na tela. Quando o jogador completa 15 pichações, a cena "telaGanhou" é carregada.


 >            using System.Collections;
 >            using System.Collections.Generic;
 >            using UnityEngine;


 >            public class Spray : MonoBehaviour
 >             {
 >            	   Ray raio; // um raio usado para detectar colisões
 >            	   Vector3 point; // um vetor para armazenar coordenadas
 >            
 >            	   public LayerMask ignorar; // uma máscara de camada para especificar quais camadas ignorar ao lançar um raio
 >            	   public Camera cam; // uma referência à câmera principal
 >             	   public GameObject imagePrefab; // um prefab de imagem que será instanciado ao "pichar"
 >            	   public Rigidbody rb; // uma referência ao componente Rigidbody
 >            	   public AudioSource somGrafite; // um componente de áudio para reproduzir um som ao "pichar"
 >            
 >            	   private int quantPicha = 0; // um contador para rastrear quantas vezes o jogador "pichou"
 >                private bool ContarTempoGrafite = false; // uma flag para controlar o temporizador
 >                private float tempoGrafite = 0f; // um temporizador para controlar o tempo entre as pichações

 >                   void Update() // Se ContarTempoGrafite é true, tempoGrafite é incrementado com o tempo decorrido desde o último frame (Time.deltaTime).
 >                                 // Se tempoGrafite estiver entre 2 e 4 segundos, ContarTempoGrafite é resetado para false e tempoGrafite é zerado.
 >                	{
 >                  	  if(ContarTempoGrafite){
 >                       	 tempoGrafite += 1* Time.deltaTime;
 >                       	 if(tempoGrafite >= 2 && tempoGrafite <= 4){
 >                        	    ContarTempoGrafite = false;
 >                         	  tempoGrafite = 0;
 >                      	  }
 >                  	  }
 >                 	  if(!ContarTempoGrafite){
 >                      	  if (Input.GetMouseButtonDown(0))
 >                      	  {
 >                           	 point = new Vector3(cam.pixelWidth / 2, cam.pixelHeight / 2, 0); // Define point como o ponto central da tela.
 >                         	  raio = cam.ScreenPointToRay(point); // Cria um raio a partir da câmera passando por point.
 >                         	  RaycastHit hit;
 >                          	 float maxDistance = 6.0f; // Define maxDistance como 6.0f.
 >                           	 if (Physics.Raycast(transform.position, transform.TransformDirection(Vector3.forward), out hit, maxDistance, ~ignorar ))
 >                          	  {
 >                                  	  Debug.DrawRay(transform.position, transform.TransformDirection(Vector3.forward) * hit.distance, Color.yellow);
 >                                 	  quantPicha++;
 >                                 	  ContarTempoGrafite = true;
 >                                  	  somGrafite.Play();
 >                
 >                                   	 GameObject image = Instantiate(imagePrefab, hit.point, Quaternion.LookRotation(hit.normal));
 >                                  	  image.transform.position += hit.normal * 0.01f;
 >                              	  Debug.Log(1);
 >                            }
 >                        }
 >                     }
 >                  }
 >                }

Entretanto, é necessário um script anexado ao personagem jogável, a seguir o script abordado está anexado ao script de movimentação.


 >            		void OnTriggerStay(Collider collider)
 >             {
 >               		 if (Input.GetMouseButton(0) && collider.gameObject.tag == "pichar")
 >                 {
 >                  		  SceneManager.LoadScene("menu");
 >                         }
 >                     }
 >                }


##


# Criação: Gerando Carros na cena

Como comentado, os carros são gerados de maneira aleátorio seguindo apenas um sentido na pista, fazendo com que o jogador seja surpreendido e tenha que desviar dos carros constantes que aparecem.

## Representação na Cena

https://github.com/user-attachments/assets/db1f8793-946f-4345-bbb1-b2341659421a

Esse código cria carros em pontos de spawn especificados repetidamente ao longo do tempo.

 >            using System.Collections;
 >            using System.Collections.Generic;
 >            using UnityEngine;

 >            public class SpawnarCarros : MonoBehavior // criando uma classe chamada SpawnarCarros que herda de MonoBehaviour. 
 >          {
 >            public Transform[] spawnpoint; // Declara uma variável pública chamada spawnpoint, que é um array (ou lista) de pontos de spawn (lugares onde os carros vão aparecer). Definindo, posição, rotação e escala.
 >            public GameObject carro; // Declara uma variável pública chamada carro, que é do tipo GameObject.

 >            private void Start() // Chamado uma vez quando o jogo começa.
 >             {
 >            InvokeRepeating("SpawnCarro", 1, 2); // Esta linha de código faz com que o Unity chame repetidamente o método SpawnCarro, começando 1 segundo após o início do jogo e repetindo a cada 2 segundos.
 >             }

 >            void SpawnCarro() // Método responsável por criar os carros no jogo.
 >             {
 >            Quaternion valorRotacao = Quaternion.Euler(0f, 90f, 0f); // Criamos uma variável chamada valorRotacao que define a rotação do carro quando ele for instanciado. O carro vai ser rotacionado em 90 graus, eixo Y.
 >            int r = Random.Range(0,spawnpoint.Length); // Esta linha escolhe um número aleatório r, selecionar um dos pontos de spawn disponível no spawnpoint.
 >            GameObject Carro = Instantiate(carro, spawnpoint[r].position, valorRotacao); //  Instanciamos um novo carro no jogo. O carro será colocado na posição do ponto de spawn escolhido aleatoriamente.
 >            Carro.tag = "carroSpawn"; // Define uma "tag" para o carro recém-criado, que é uma forma de identificar o objeto como um "carroSpawn".
 >             }
 >          }


##


# Mudança de cena: Voltar Fase

Ao colidir ao carro ou ser pego pelo policial, o jogador é levado para a tela de Derrota, e com apenas um click na imagem apresentada, ele voltada para o ínicio da fase, começando do zero as contagens novamente. 

Ao completar a fase, ele é apresentado a tela de vitória e tem a possibilidade de jogar mais uma vez. 

## Representação na Cena

## Derrota
![44dbb6c3-af68-4fca-b195-82156ff96733](https://github.com/user-attachments/assets/68f0ca8a-2409-4c80-8680-fde417cca37c)

## Vitória 
![78cd593a-e360-4530-9600-77802b5d16c1](https://github.com/user-attachments/assets/c834cddc-0e39-452e-9cb5-f399aa34e35c)


## Script 


Usamos esse código para mudar uma cena, ele foi anexado a um botão que, quando clicado, retorna o jogador a cena principal.

 >            using System.Collections;
 >            using System.Collections.Generic;
 >            using UnityEngine;
 >            using UnityEngine.SceneManagement;

 >            public class VoltarFase : MonoBehaviour
 >          {
 >            // Start is called before the first frame update public void Voltar ()
 >             {
 >            SceneManager.LoadScene("CenaJogo"); // Faz a cena do jogo mudar. Ela usa o SceneManager para carregar uma cena específica chamada "CenaJogo".
 >             }
 >            
 >          }

##

# Implementação do Scroll 


## Script


Este código é responsável por fazer reaparecer o scroll do mouse na tela.


 >            using System.Collections;
 >            using System.Collections.Generic;
 >            using UnityEngine;

 >            public class VoltarScroll : MonoBehaviour
 >          {
 >            // Start is called before the first frame update 

 >            void Start()
 >            {
 >            Cursor.lockState = CursorLockMode.None; // Define estado do cursor,  Cursor.lockState controla como o cursor se comporta na tela. CursorLockMode.None significa que o cursor ficará visível e livre para se mover pela tela.
 >            }

 >            // Update is called once per frame
 >            void Update()
 >              {
 >              }
 >          }

