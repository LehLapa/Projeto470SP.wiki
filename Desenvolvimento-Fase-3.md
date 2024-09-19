# Desenvolvimento Fase: Museu CCBB (Centro Cultural Banco do Brasil)

Nessa wiki iremos abordar como foi realizada toda a produção da cena, dentre: mecâncias, funcionalidades, movimentações e etc. Desenvolvido na Game Engine Unity, o jogador deverá adentrar ao Museu, se atentando com os policiais que rondam o local, e desta forma, coletar os ossos posicionados no ambiente. Ao coletar todos, a sirene de perigo despara, o jogador deverá sair o quanto antes do ambiente sem ser pego pelos policiais enquanto deixa suas marcas (grafites) na parede. Escapando do local, as portas se fecham e o jogo se finaliza, e de extrema importância, não deixe ser pego pelos policiais, você irá reiniciar toda sua trajetória perdendo sua pontuação acumulada, muito cuidado! 

Atenção, os grafites realizados não possuem restrições, assim o jogador pode realizar quantos grafites quiser, a contagem será exibida no final ao concluir a cena. 

# Integrantes 

- **Aluna**: Fernanda Viana Marcelino

- **Aluna**: Letícia da Lapa Silva

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay

 O link a seguir, irá encaminha-lo para o Google Drive, ao qual possui a Gameplay Finalizada com personagem jogável, cenário, efeitos especiais/habilidade e efeitos sonoros.

Clique aqui para assistir à gameplay: [Gameplay Completa](https://drive.google.com/file/d/12kpbjVeRUbEOj8eD6okIJ3zE9fH2hDpT/view?usp=sharing)

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: **2023.2.11f1**

# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive: [Acesso ao Jogo](https://drive.google.com/file/d/13kZj8K9xa5xr927mjiC08KY6ZkCmwNQy/view)

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados 

A criação da modelagem do Museu CCBB (Centro Cultural do Banco do Brasil) e Titanossauro foi realizada por Letícia da Lapa.

**Unity Asset Store**

<img height="125" src="https://github.com/user-attachments/assets/ef76d4bd-76d9-441b-b365-5b5f53d532df">

<img height="125" src="https://github.com/user-attachments/assets/5d9b3484-92ad-4043-bba2-9716a851608c">

**CgTrader**

<img height="500" width="950" src="https://github.com/user-attachments/assets/df673868-c294-46a8-88db-2fbcf2ce4434">

# Efeitos Sonoros Utilizados

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Handcuffs - Sound Effect](https://www.youtube.com/watch?v=2TBpxlnEv48) (Audio Algemas)

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Spray Paint Sound Effect](https://www.youtube.com/watch?v=o0OjLB2A0VQ) (Audio ao usar a habilidade)

Audios também utilizados mas sem link para adicionar no momento. 

- Sound Effect Ambiente período da Noite

- Sound Effect Sirene (Alerta)

# **Desenvolvimento**

A seguir, vamos abordar como foi todo o processo detalhado de desenvolvimento da cena representada abaixo.

![image](https://github.com/user-attachments/assets/bdd03e4e-af0a-43ca-baee-b148db0699f8)

##


# **Câmera**
A câmera é um elemento muito importante para cena, rotacionando de forma consistente e movimentando também o jogador com ela. 

# **Representação na Cena**

https://github.com/user-attachments/assets/f85098e0-b249-49a4-aea4-294b00c44e96

# **Script da Câmera**

<img height="410" width="450" src="https://github.com/user-attachments/assets/12d49032-6ae0-40b6-9d78-a928d4517f3b">
<img height="400" width="400" src="https://github.com/user-attachments/assets/0f3ae123-1905-45b4-ad9d-c4ef1b27f70f">


>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class RotacaoCamera : MonoBehaviour
>		{
>    			private float rotacaoY; // armazena a rotação vertical da câmera, baseada no movimento do mouse.
>
>    			public Transform alvo; // é o objeto que a câmera segue
>    			public Transform posicaoCamera; // a posição original desejada para a câmera.
>    			public float ajusteCamera; // um valor para ajustar a posição da câmera ao colidir com objetos.
>
>    			private RaycastHit hit; // armazena informações sobre colisões de raios (raycasts)
>    			private Vector3 initialPosition; // posição inicial da câmera


>    		// Start is called before the first frame update
>  		 void Start()
>    		{
>        
>    		}
>

>    		// Update is called once per frame
>    		void Update()
>    		{
>        		float movimentoMouseY = Input.GetAxis("Mouse Y"); // captura o movimento do mouse no eixo Y e armazena o valor do movimento do mouse
>        		rotacaoY += movimentoMouseY; // adiciona o valor do movimento do mouse à variável rotacaoY, atualizando a rotação vertical acumulada
>        		rotacaoY = Mathf.Clamp(rotacaoY, -30, 30); // limita o valor de rotacaoY para ficar entre -30 e 30 graus, evitando que a câmera rotacione demais
>        		transform.localEulerAngles = new Vector3(-rotacaoY, 0f, 0f); // A câmera se move para cima ou para baixo
>
>        		// Ajustar camera se colidir com algum objeto
>
>        		if (Physics.Linecast(alvo.position, transform.position, out hit)) // dispara um raio entre o alvo e a câmera para verificar se há algum obstáculo no caminho. Se houver colisão, armazena as informações no hit
>        		{
>            			transform.position = hit.point + transform.forward * ajusteCamera; // se houver colisão, a câmera é movida para o ponto de impacto
>        		}
>       			else
>        		{
>            			transform.position = Vector3.Lerp(transform.position, posicaoCamera.position, Time.deltaTime); // se não houver colisão, move suavemente a câmera de volta para sua posição desejada
>        		}
>   		  }
>	  }
>
>

## 

# **Movimentação**

Outro fator importante é a movimentação, utilizamos as teclas W, A, S, D.
- **Tecla W**: Pressione para mover o personagem para a frente.
- **Tecla A**: Pressione para mover o personagem para a esquerda.
- **Tecla S**: Pressione para mover o personagem para trás.
- **Tecla D**: Pressione para mover o personagem para a direita.

Nesta fase foi implementado um diferencial, o jogador tem a possibilidade de efetuar o Sprint ao pressionar Shift juntamente com a Tecla W ou demais teclas de movimentação.

# **Representação na Cena**

https://github.com/user-attachments/assets/40b266c9-dec8-45b2-bc25-0a6a5b2e41e5

# **Script de Movimentação**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class MoverPlayer : MonoBehaviour
>		{
>   			private float velocidade; // armazena a velocidade atual do jogador
>    			public float velocidadeAndando; // a velocidade que o jogador se move ao andar
>        		public float velocidadeCorrendo; // a velocidade que o jogador se move ao correr
>    
>           		public float velocidadeRotacao; // define a velocidade com que o jogador gira
>           		private Animator animator; // responsável por controlar as animações do jogador
>           		private float velocidadeQueda; // armazena a velocidade com que o jogador cai ao pular ou cair de uma superfície
>           		private CharacterController controller; // referencia o componente CharacterController, usado para controlar o movimento do jogador no Unity

>           		// Start is called before the first frame update
>          		 void Start()
>           		{
>               		       animator = GetComponent<Animator>(); // obtém o componente Animator anexado ao GameObject
>               		       controller = GetComponent<CharacterController>(); // obtém o componente CharacterController anexado ao GameObject
>               		       Cursor.lockState = CursorLockMode.Locked; //  trava o cursor no meio da tela para impedir que ele saia da janela do jogo
>           		}


>           		// Update is called once per frame
>           		void Update()
>           		{  
>               		       	animator.SetInteger("valores", 0); // Define estado de "parado" do jogador
>
>              		       		if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.S) || Input.GetKey(KeyCode.D)){ //  Verifica se ta andando e verifica se o jogador está pressionando uma das teclas de movimento
>                  		       	animator.SetInteger("valores", 1); // se estiver se movendo, muda para valor 1
>                 		        velocidade = velocidadeAndando; // define a velocidade de movimento para a velocidade de andar
>               	}
>
>              		       		 if(Input.GetKey(KeyCode.W) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.A) &&        		       		       		              		       		               		       		               		       		 
>                                     Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.S) && Input.GetKey(KeyCode.LeftShift) || 
>                                     Input.GetKey(KeyCode.D) && Input.GetKey(KeyCode.LeftShift)){ // verifica se o jogador está segurando a tecla de movimento e Shift
>                       		         animator.SetInteger("valores", 2); // Add valor 2, o que pode acionar animação de corrida 
>                       		         velocidade = velocidadeCorrendo; //velocidade de movimento para a velocidade de corrida
>                   	}
>
>                   		          Vector3 movimento = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical")); //capturam o input de movimento nas direções horizontal
>                  		          movimento = transform.TransformDirection(movimento); // Ajusta movimento para andar na direção que está olhando
>
>                  	if (controller.isGrounded) // verifica se o personagem está no chão
>                          {
>                              	velocidadeQueda = 0f; // reseta a velocidade de queda se o jogador está no chão
>
>                          if(Input.GetKey(KeyCode.Space)){ // verifica se a barra de espaço foi pressionada
>                          velocidadeQueda = 2f; // define uma velocidade de salto
>                               }
>                          }
>                        else
>                         {
>                              	velocidadeQueda -= 9.8f * Time.deltaTime; // aplica a gravidade ao personagem
>                         }
>
>                        movimento.y = velocidadeQueda; // ajusta o eixo Y do movimento com base na gravidade ou salto
>
>                        controller.Move(movimento * velocidade * Time.deltaTime); // move o jogador com base no vetor de movimento ajustado pela velocidade e pelo tempo
>
>                        float movimentoMouse = Input.GetAxis("Mouse X"); // captura o movimento do mouse no eixo X
>                        transform.Rotate(0, movimentoMouse * velocidadeRotacao, 0); // girar em torno de si mesmo com base no movimento do mouse e na velocidade de rotação configurada
>                      	}
>      }
>
>


##


# **Coleta de Ossos**

A coleta de ossos é um dos puzzels planejado para essa cena. O jogador deverá coleta-los para concluir o desafio. 

# **Representação na Cena**

https://github.com/user-attachments/assets/e728c892-785e-4589-89db-c62d4245db76

# **Script Coleta de Ossos**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;


>		public class PlayerAreas : MonoBehaviour
>		{
>    			public GameObject textoOssosColetados; // referência ao elemento de texto que exibe a quantidade de ossos coletados.
>    			public Text mensagem; // texto usado para exibir mensagens ao jogador.
>
>    			public AudioSource somColeta; // som reproduzido quando o jogador coleta um osso
>    			public GameObject somAlarme; // som de alarme ativado ao fim da coleta dos ossos
>    			public GameObject objetoFim; // referência ao objeto que aparece no final, quando todos os ossos são coletados
>
>    			public int ossosColetados; // conta quantos ossos o jogador já coletou
>
>    			private bool ossosHabilitados = false; // indica se os ossos estão habilitados para serem coletados


>    			// Start is called before the first frame update
>    		void Start()
>    		{
>        
>    		}
>

>

>    			// Update is called once per frame
>    		void Update()
>    		{
>        		ColetaDeOssos(); // chamada para verificar a lógica de coleta
>    		}
>
>    		void OnTriggerEnter(Collider other){ // chamado quando o jogador entra em uma área que possui um Trigger
>        		if(other.gameObject.CompareTag("areaObjetivo")){ // verifica se o objeto com o qual o jogador colidiu tem a tag areaObjetivo
>            			mensagem.enabled = true; // habilita a exibição da mensagem
>            			mensagem.text = "Colete os ossos do Titanossauro para montar seu fóssil"; // define o texto explicando o próximo objetivo
>            			Invoke("habilitarOssosPegos", 4); // chama o método habilitarOssosPegos após 4 segundos
>            			Destroy(other.gameObject); // destrói o objeto da área objetivo
>        		       }
>
>        		if(other.gameObject.CompareTag("itens")){ //  verifica se o jogador coletou um item com a tag itens
>           		ossosColetados++; // incrementa o número de ossos coletados
>            		Destroy(other.gameObject); // destrói o item coletado
>            		somColeta.Play(); // toca o som de coleta
>        	       }
>    	  }
>
>    		void habilitarOssosPegos(){ // desabilita a mensagem de objetivo e habilita a coleta de ossos
>        		mensagem.enabled = false; // desativa a exibição da mensagem
>        		mensagem.text = ""; // limpa o texto da mensagem
>        		ossosHabilitados = true; // permite que o jogador comece a coletar ossos
>    		}
>
>    		void ColetaDeOssos(){ // controla a lógica de coleta de ossos e o progresso do jogador
>        		if(ossosHabilitados){ // verifica se a coleta de ossos está habilitada
>            		textoOssosColetados.SetActive(true); // exibe o texto que mostra o número de ossos coletados
>            		textoOssosColetados.GetComponent<Text>().text = "Ossos coletados: " + ossosColetados + "/15"; // atualiza o texto com o número de ossos coletados e o total de 15
>
>            		if(ossosColetados >= 15){ // verifica se o jogador já coletou 15 ossos
>                		objetoFim.SetActive(true); // exibe o objeto de fim de jogo 
>                		somAlarme.SetActive(true); // toca o som de alarme quando o jogador coleta todos os ossos
>                		textoOssosColetados.SetActive(false); // desativa o texto de coleta de ossos
>                		mensagem.enabled = true; // exibe uma nova mensagem de objetivo
>                		mensagem.text = "Saia do local sem ser visto pelos policiais, enquanto grafita"; // informa o jogador sobre a próxima missão
>                		ossosHabilitados = false; //  desabilita a coleta de ossos
>            		 } 
>                  }
>   	    }
>     }


##


# **Policiais**

Os policiais na cena devem vigiar as áreas, como seguranças do Museu, e prender o jogador caso ele entre em seu campo de visão.

# **Representação na Cena**

https://github.com/user-attachments/assets/1a7f1048-1dfa-4982-9ed4-050a08491e66

# **Script Policiais**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class Policiais : MonoBehaviour
>		{
>    			public Transform[] locaisCaminho;  // array de Transform que armazena os diferentes pontos do caminho que os policiais irão seguir
>    			public float velocidade; // velocidade com que os policiais se movem
>    			private int localAtual = 0;  // índice que acompanha o ponto de destino atual no array locaisCaminho

>    		void Start(){
>        
>    		} 

>    		void Update()
>    		{
>        		if (localAtual < locaisCaminho.Length) //  verifica se o policial ainda não atingiu o último ponto do caminho
>       	{
>            		Vector3 direction = (locaisCaminho[localAtual].position - transform.position).normalized; // calcula a direção do próximo ponto no caminho, subtraindo a posição atual do policial da posição do próximo ponto
>            		transform.position += direction * velocidade * Time.deltaTime; // move o policial na direção calculada, com base na sua velocidade e no tempo
>            		transform.LookAt(locaisCaminho[localAtual]); // faz o policial "olhar" para o próximo ponto no caminho
>
>            	if (Vector3.Distance(transform.position, locaisCaminho[localAtual].position) < 1f) // verifica se o policial está a uma distância menor que 1 unidade do ponto atual no caminho (se ele está perto o suficiente para considerar que chegou ao destino)
>            	{
>                	localAtual++; //  incrementa o índice localAtual para mover o policial para o próximo ponto do caminho
>                	if (localAtual == locaisCaminho.Length) // se o policial atingir o último ponto do caminho, redefine o índice para 0, volta pro primeiro ponto
>                	{
>                    		localAtual = 0;
>                	}
>            	 }
>            }    
>         }
>      } 


##


# **Mecânica Stealth - Visão Policiais**

Esse é o fator principal para o jogador concluir nessa fase, o Stealth. O policial usa um holofote para representar sua visão, ao detectar o player em seu campo de visão, a cor da luz mudará (informando que o jogador foi preso) após isso, será apresentado a tela de Derrota.


# **Representação na Cena**

https://github.com/user-attachments/assets/20c16d61-ddb3-4e94-bcbd-a495a269dec0

# **Script Visão Policiais**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class PoliciaisVisao : MonoBehaviour
>		{
>    			public Light spotLight; // referência à luz usada para representar a visão do policial
>    			public float areaDetectar; // distância máxima em que o policial pode detectar o jogador
>    			public GameObject player; // referência ao objeto do jogador
>    			public LayerMask LayersBloqueadas; //  máscara de camadas que define os obstáculos que podem bloquear a visão do policial
>
>    			public GameObject telaGameOver; // referência à tela de "Game Over" que será exibida quando o jogador for pego
>

>    		void Start()
>    		{
>        		spotLight.color = Color.white;
>    		}
>

>    		void Update()
>    		{
>        		Vector3 directionToPlayer = player.GetComponent<Transform>().position - transform.position; // calcula a direção do policial até o jogador subtraindo a posição do policial da posição do jogador
>
>        		float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer); // calcula o ângulo entre a direção para onde o policial está olhando (transform.forward) e a direção até o jogador
>
>        		if (angleToPlayer < spotLight.spotAngle / 2 && directionToPlayer.magnitude <= areaDetectar) // verifica se o jogador está dentro do cone de visão do holofote e dentro da distância máxima de detecção
>        		{
>            		if (!Physics.Linecast(transform.position, player.GetComponent<Transform>().position, LayersBloqueadas)) // verifica se há algum obstáculo entre policial e jogador
>            		{
>                		spotLight.color = Color.red; // quando pego muda pra vermelho
>                		player.GetComponent<MoverPlayer>().enabled = false; // desativa o script que controla o movimento do jogador
>                		player.GetComponent<Rigidbody>().isKinematic = true; // torna o corpo do jogador cinemático
>                		player.GetComponent<Animator>().SetInteger("valores", 0); // ajusta o estado da animação do jogador
>                		GetComponent<Policiais>().velocidade = 0; // ajusta a velocidade do policial para zero, parando-o após detectar o jogador
>                		Invoke("aparecerGameOver", 2); //  chama o método aparecerGameOver() após 2 segundos, para exibir a tela de Game Over
>            		}
>        	}
>        		else{
>            			spotLight.color = Color.white; // se o jogador não for detectado, a cor do holofote permanece branca
>        			}
>    		}
>
>    		void aparecerGameOver(){
>        		telaGameOver.SetActive(true); // ativa a tela de "Game Over" no jogo
>        		Cursor.lockState = CursorLockMode.None; // Libera cursor do jogador após Game Over
>    			}
>     }
>


##


# **Pichação (Habilidade)**

A habilidade de pichação será apresentada e de muita importância em todo o desenvolvimento, está definida para iniciar ao clicar com o botão Esquerdo do Mouse (0).

# **Representação na Cena**

https://github.com/user-attachments/assets/0f22aa67-204b-4054-8a46-08b6e8d143de

# **Script de Pichação**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;

>		public class Pichar : MonoBehaviour
>		{
>   			Ray ray; // Cria raio para definir o ponto onde irá o grafite
>    			Vector3 point; // armazena a posição do centro da tela
>
>    			public Camera _camera; // referência à câmera do jogo
>    			public GameObject imagePrefab; // objeto prefab que será instanciado para representar o grafite
>
>    			public AudioSource somGrafite; // som que será reproduzido quando o jogador grafitar
>
>    			private bool ContarTempoGrafite = false; // controla se o tempo para o próximo grafite deve ser contado
>    			private float tempoGrafite = 0f; // cronômetro que impede o jogador de grafitar várias vezes seguidas
>
>    			public int grafitesFeitos; // contador de quantos grafites foram feitos
>    			public Text textGrafitesFeitos; // Para exibir numeros de grafites feitos


>    		void Update()
>    		{
>        		textGrafitesFeitos.text = "Grafites feitos: " + grafitesFeitos; // atualiza o texto na interface para exibir quantos grafites o jogador já fez
>
>        			if(ContarTempoGrafite){ // verifica se o cronômetro de tempo de grafite está ativo
>            			tempoGrafite += 1* Time.deltaTime; // aumenta o cronômetro baseado no tempo real, segundos
>            			if(tempoGrafite >= 2 && tempoGrafite <= 4){ // impede que o jogador grafite rapidamente
>                		ContarTempoGrafite = false; // desativa o temporizador para permitir que o jogador grafite novamente
>                		tempoGrafite = 0; // reseta o cronômetro
>            			}
>        	}
>
>
>        	if(!ContarTempoGrafite){ //  verifica se o jogador pode grafitar, se o temporizador de grafite não está ativo
>            		if (Input.GetMouseButtonDown(0)) // detecta se o jogador pressionou o botão esquerdo do mouse
>            		{
>                		point = new Vector3(_camera.pixelWidth / 2, _camera.pixelHeight / 2, 0); // define o ponto central da tela
>                		ray = _camera.ScreenPointToRay(point); // cria um raio a partir do ponto central da tela 
>	
>                		RaycastHit hit;
>
>               		float maxDistance = 500f; // define a distância máxima em que o grafite pode ser aplicado
>
>                	if (Physics.Raycast(ray, out hit, maxDistance)) //  lança o raio e verifica se ele colidiu com algum objeto 
>                		{
>                    			if (hit.transform.gameObject.CompareTag("predios")) // verifica se o objeto atingido pelo raio é um prédio
>                    		{
>                        		ContarTempoGrafite = true; // inicia o cronômetro, impedindo que o jogador faça outro grafite imediatamente
>                        		somGrafite.Play(); // toca o som de grafite
>                        		grafitesFeitos++; // incrementa o número de grafites feitos
>
>                        	GameObject image = Instantiate(imagePrefab, hit.point, Quaternion.LookRotation(hit.normal)); // cria uma instância do prefab de imagem no ponto onde o raio atingiu
>                        	image.transform.position += hit.normal * 0.01f; //  ajusta a posição da imagem um pouco para fora da superfície
>                   		 }
>                	}
>            	    }
>             }	
>         }
>     }


##


# **Mudança de Cena - Fim Fase**

Este script controla o fim da fase no jogo. Quando o jogador entra na área de colisão, exibe a mensagem e depois de 5 segundos ativa a tela de fim de fase, mostrando também os grafites realizados ao longo do jogo.

# **Representação na Cena**

### **Derrota**

![image](https://github.com/user-attachments/assets/42f5660f-003c-4059-b7a8-a407a7ad18b8)

### **Vitória**

![image](https://github.com/user-attachments/assets/0770c102-0bfe-4cbf-a487-02e7c3e34923)

# **Script Mudança de Cena**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;
>
>		public class fimFase : MonoBehaviour
>		{
>   				public Text mensagem; // texto exibido na tela ao final da fase
>   				public Text textoTela; // texto que aparece na tela quando o jogador escapa
>    				public Pichar grafites; // referência ao script Pichar, utilizado para acessar o número de grafites feitos pelo jogador
>    				public GameObject telaFimFase; // tela de finalização da fase que aparece ao término do jogo
>    				public GameObject audios; // objeto que controla o som de fundo ou efeitos de áudio do jogo
>    				public GameObject portaMuseu; // objeto da porta do museu que se abre quando o jogador escapa
>    				public GameObject player; // referência ao jogador, usada para desativar o movimento


>    		// Start is called before the first frame update
>   		void Start()
>    		{
>        
>    		}

>    		// Update is called once per frame
>   		 void Update()
>    		{
>        
>    		}

>   		 void OnTriggerEnter(Collider other){ // este método é chamado quando outro objeto entra na área de colisão
>        		if(other.gameObject.CompareTag("Player")){ // verifica se o objeto que entrou na área de colisão tem a tag "Player"
>            		textoTela.enabled = true; // ativa o texto na tela para que seja visível
>            		textoTela.text = "Você escapou!"; // altera o texto para "Você escapou!"
>            		portaMuseu.SetActive(true); // ativa a porta do museu
>            		Invoke("final", 5); // chama o método final() após um atraso de 5 segundos
>        		}
>    		}

>    		void final(){
>        		telaFimFase.SetActive(true); // ativa a tela de finalização da fase
>        		mensagem.text = "Vezes que deixou sua arte: " + grafites.grafitesFeitos; // atualiza a mensagem para exibir quantos grafites o jogador fez
>        		audios.SetActive(false); // desativa os sons do jogo
>        		player.GetComponent<MoverPlayer>().enabled = false; // desativa o script de movimento do jogador
>        		Cursor.lockState = CursorLockMode.None; // libera o cursor do mouse
>    			}
>	  }
>


##


# **Reiniciar**

Este código define um botão que, quando clicado, reinicia a cena Fase 3.

# **Representação na Cena**

![image](https://github.com/user-attachments/assets/c95e72e8-b942-44a7-b19a-44da5ba240d6)

# **Script Botão de Reiniciar**


>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.SceneManagement;

>		public class BotoesFuncoes : MonoBehaviour
>		{
>    		public void Reiniciar(){ // método público que será chamado quando o botão associado a ele for pressionado
>        		SceneManager.LoadScene("Fase_3"); // carrega a cena chamada "Fase_3" usando o gerenciador de cenas do Unity
>    				}
>		}


##


## **Iluminação**

Todas as luzes utilziadas foram do estilo Spot, em tons quentes e com ângulos abertos para melhor iluminação.

### **Visão Interna**

![image](https://github.com/user-attachments/assets/070c0477-91c5-4b64-8319-302110c77b51)

### **Visão Externa**

![image](https://github.com/user-attachments/assets/ca30bfb2-4261-4248-9f5a-8e9687f43559)
