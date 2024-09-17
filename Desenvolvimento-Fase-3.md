# Desenvolvimento Fase: Museu CCBB (Centro Cultural Banco do Brasil)

# Integrantes 

- **Aluna**: Fernanda Viana Marcelino

- **Aluna**: Letícia da Lapa Silva

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay

 O link a seguir, irá encaminha-lo para o Google Drive, ao qual possui a Gameplay Finalizada com personagem jogável, cenário, efeitos especiais/habilidade e efeitos sonoros.

Clique aqui para assistir à gameplay:

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: **2023.2.11f1**

# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive:

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados 

A criação do Museu CCBB (Centro Cultural do Banco do Brasil) e Titanossauro foi realizada por Letícia da Lapa.

**Unity Asset Store**

<img height="125" src="https://github.com/user-attachments/assets/ef76d4bd-76d9-441b-b365-5b5f53d532df">

<img height="125" src="https://github.com/user-attachments/assets/5d9b3484-92ad-4043-bba2-9716a851608c">

**CgTrader**

<img height="500" width="900" src="https://github.com/user-attachments/assets/df673868-c294-46a8-88db-2fbcf2ce4434">

# Efeitos Sonoros Utilizados

# **Desenvolvimento**

A seguir, vamos abordar como foi todo o processo detalhado de desenvolvimento da cena representada abaixo.

(Foto Cena Geral)

# **Câmera**
A câmera é um elemento muito importante para cena, rotacionando de forma 360° movimentando também o jogador com ela. 

# **Representação na Cena**

# **Script da Câmera**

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

# **Script de Movimentação**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class MoverPlayer : MonoBehaviour
>		{
>   			private float velocidade;
>    			public float velocidadeAndando;
>        		public float velocidadeCorrendo;
>    
>           		public float velocidadeRotacao;
>           		private Animator animator;
>           		private float velocidadeQueda;
>           		private CharacterController controller;

>           		// Start is called before the first frame update
>          		 void Start()
>           		{
>               		       animator = GetComponent<Animator>();
>               		       controller = GetComponent<CharacterController>();
>               		       Cursor.lockState = CursorLockMode.Locked;
>           		}


>           		// Update is called once per frame
>           		void Update()
>           		{  
>               		       	animator.SetInteger("valores", 0);
>
>              		       		if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.S) || Input.GetKey(KeyCode.D)){
>                  		       	animator.SetInteger("valores", 1);
>                 		        velocidade = velocidadeAndando;
>               	}
>
>              		       		 if(Input.GetKey(KeyCode.W) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.A) &&        		       		       		              		       		               		       		               		       		 
>                                     Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.S) && Input.GetKey(KeyCode.LeftShift) || 
>                                     Input.GetKey(KeyCode.D) && Input.GetKey(KeyCode.LeftShift)){
>                       		         animator.SetInteger("valores", 2);
>                       		         velocidade = velocidadeCorrendo;
>                   	}
>
>                   		          Vector3 movimento = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
>                  		          movimento = transform.TransformDirection(movimento);
>
>                  	if (controller.isGrounded)
>                          {
>                              	velocidadeQueda = 0f;
>
>                          if(Input.GetKey(KeyCode.Space)){
>                          velocidadeQueda = 2f;
>                               }
>                          }
>                        else
>                         {
>                              	velocidadeQueda -= 9.8f * Time.deltaTime;
>                         }
>
>                        movimento.y = velocidadeQueda;
>
>                        controller.Move(movimento * velocidade * Time.deltaTime);
>
>                        float movimentoMouse = Input.GetAxis("Mouse X");
>                        transform.Rotate(0, movimentoMouse * velocidadeRotacao, 0);
>                      	}
>      }
>
>

# **Coleta de Ossos**

A coleta de ossos é um dos puzzels planejado para essa cena. O jogador deverá coleta-los para concluir o desafio. 

# **Representação na Cena**

# **Script Coleta de Ossos**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;


>		public class PlayerAreas : MonoBehaviour
>		{
>    			public GameObject textoOssosColetados;
>    			public Text mensagem;
>
>    			public AudioSource somColeta;
>    			public GameObject somAlarme;
>    			public GameObject objetoFim;
>
>    			public int ossosColetados;
>
>    			private bool ossosHabilitados = false;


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
>        		ColetaDeOssos();
>    		}
>
>    		void OnTriggerEnter(Collider other){
>        		if(other.gameObject.CompareTag("areaObjetivo")){
>            			mensagem.enabled = true;
>            			mensagem.text = "Colete os ossos do Titanossauro para montar seu fóssil";
>            			Invoke("habilitarOssosPegos", 4);
>            			Destroy(other.gameObject);
>        		       }
>
>        		if(other.gameObject.CompareTag("itens")){
>           		ossosColetados++;
>            		Destroy(other.gameObject);
>            		somColeta.Play();
>        	       }
>    	  }
>
>    		void habilitarOssosPegos(){
>        		mensagem.enabled = false;
>        		mensagem.text = "";
>        		ossosHabilitados = true;
>    		}
>
>    		void ColetaDeOssos(){
>        		if(ossosHabilitados){
>            		textoOssosColetados.SetActive(true);
>            		textoOssosColetados.GetComponent<Text>().text = "Ossos coletados: " + ossosColetados + "/15";
>
>            		if(ossosColetados >= 15){
>                		objetoFim.SetActive(true);
>                		somAlarme.SetActive(true);
>                		textoOssosColetados.SetActive(false);
>                		mensagem.enabled = true;
>                		mensagem.text = "Saia do local sem ser visto pelos policiais, enquanto grafita";
>                		ossosHabilitados = false;
>            		 } 
>                  }
>   	    }
>     }


# **Policiais**

Os policiais na cena devem vigiar as áreas, como seguranças do Museu, e prender o jogador caso ele entre em seu campo de visão.

# **Representação na Cena**

# **Script Policiais**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class Policiais : MonoBehaviour
>		{
>    			public Transform[] locaisCaminho;  
>    			public float velocidade;
>    			private int localAtual = 0;  

>    		void Start(){
>        
>    		} 

>    		void Update()
>    		{
>        		if (localAtual < locaisCaminho.Length)
>       	{
>            		Vector3 direction = (locaisCaminho[localAtual].position - transform.position).normalized;
>            		transform.position += direction * velocidade * Time.deltaTime;
>            		transform.LookAt(locaisCaminho[localAtual]);
>
>            	if (Vector3.Distance(transform.position, locaisCaminho[localAtual].position) < 1f)
>            	{
>                	localAtual++;
>                	if (localAtual == locaisCaminho.Length)
>                	{
>                    		localAtual = 0;
>                	}
>            	 }
>            }    
>         }
>      } 


# **Mecânica Stealth - Visão Policiais**

Esse é o fator principal para o jogador concluir nessa fase, o Stealth. Ao detectar o player em seu campo de visão, a cor da luz mudará (informando que o jogador foi preso) após isso, será apresentado a tela de Derrota.

# **Representação na Cena**

# **Script Visão Policiais**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;

>		public class PoliciaisVisao : MonoBehaviour
>		{
>    			public Light spotLight;
>    			public float areaDetectar;
>    			public GameObject player;
>    			public LayerMask LayersBloqueadas;
>
>    			public GameObject telaGameOver;
>

>    		void Start()
>    		{
>        		spotLight.color = Color.white;
>    		}
>

>    		void Update()
>    		{
>        		Vector3 directionToPlayer = player.GetComponent<Transform>().position - transform.position;
>
>        		float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer);
>
>        		if (angleToPlayer < spotLight.spotAngle / 2 && directionToPlayer.magnitude <= areaDetectar)
>        		{
>            		if (!Physics.Linecast(transform.position, player.GetComponent<Transform>().position, LayersBloqueadas))
>            		{
>                		spotLight.color = Color.red;
>                		player.GetComponent<MoverPlayer>().enabled = false;
>                		player.GetComponent<Rigidbody>().isKinematic = true;
>                		player.GetComponent<Animator>().SetInteger("valores", 0);
>                		GetComponent<Policiais>().velocidade = 0;
>                		Invoke("aparecerGameOver", 2);
>            		}
>        	}
>        		else{
>            			spotLight.color = Color.white;
>        			}
>    		}
>
>    		void aparecerGameOver(){
>        		telaGameOver.SetActive(true);
>        		Cursor.lockState = CursorLockMode.None;
>    			}
>     }
>

# **Pichação (Habilidade)**

A habilidade de pichação será apresentada e de muita importância em todo o desenvolvimento, está definida para iniciar ao clicar com o botão Direito do Mouse (0).

# **Representação na Cena**

# **Script de Pichação**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;

>		public class Pichar : MonoBehaviour
>		{
>   			Ray ray;
>    			Vector3 point;
>
>    			public Camera _camera;
>    			public GameObject imagePrefab;
>
>    			public AudioSource somGrafite;
>
>    			private bool ContarTempoGrafite = false;
>    			private float tempoGrafite = 0f;
>
>    			public int grafitesFeitos;
>    			public Text textGrafitesFeitos;


>    		void Update()
>    		{
>        		textGrafitesFeitos.text = "Grafites feitos: " + grafitesFeitos;
>
>        			if(ContarTempoGrafite){
>            			tempoGrafite += 1* Time.deltaTime;
>            			if(tempoGrafite >= 2 && tempoGrafite <= 4){
>                		ContarTempoGrafite = false;
>                		tempoGrafite = 0;
>            			}
>        	}
>
>
>        	if(!ContarTempoGrafite){
>            		if (Input.GetMouseButtonDown(0))
>            		{
>                		point = new Vector3(_camera.pixelWidth / 2, _camera.pixelHeight / 2, 0);
>                		ray = _camera.ScreenPointToRay(point);
>	
>                		RaycastHit hit;
>
>               		float maxDistance = 500f;
>
>                	if (Physics.Raycast(ray, out hit, maxDistance))
>                		{
>                    			if (hit.transform.gameObject.CompareTag("predios"))
>                    		{
>                        		ContarTempoGrafite = true;
>                        		somGrafite.Play();
>                        		grafitesFeitos++;
>
>                        	GameObject image = Instantiate(imagePrefab, hit.point, 				Quaternion.LookRotation(hit.normal));
>                        	image.transform.position += hit.normal * 0.01f;
>                   		 }
>                	}
>            	    }
>             }	
>         }
>     }


# **Mudança de Cena - Fim Fase**
# **Representação na Cena**

# **Script Mudança de Cena**

>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.UI;
>
>		public class fimFase : MonoBehaviour
>		{
>   				public Text mensagem;
>   				public Text textoTela;
>    				public Pichar grafites;
>    				public GameObject telaFimFase;
>    				public GameObject audios;
>    				public GameObject portaMuseu;
>    				public GameObject player;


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

>   		 void OnTriggerEnter(Collider other){
>        		if(other.gameObject.CompareTag("Player")){
>            		textoTela.enabled = true;
>            		textoTela.text = "Você escapou!";
>            		portaMuseu.SetActive(true);
>            		Invoke("final", 5);
>        		}
>    		}

>    		void final(){
>        		telaFimFase.SetActive(true);
>        		mensagem.text = "Vezes que deixou sua arte: " + grafites.grafitesFeitos;
>        		audios.SetActive(false);
>        		player.GetComponent<MoverPlayer>().enabled = false;
>        		Cursor.lockState = CursorLockMode.None;
>    			}
>	  }
>

# **Reiniciar**
# **Representação na Cena**

# **Script Botão de Reiniciar**


>		using System.Collections;
>		using System.Collections.Generic;
>		using UnityEngine;
>		using UnityEngine.SceneManagement;

>		public class BotoesFuncoes : MonoBehaviour
>		{
>    		public void Reiniciar(){
>        		SceneManager.LoadScene("Fase_3");
>    				}
>		}

## **Iluminação**
