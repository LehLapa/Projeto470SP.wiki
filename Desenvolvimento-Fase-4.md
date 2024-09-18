# Desenvolvimento Fase: Estação da Luz 

# Integrantes 

- **Aluno**: Carlos Alarcon

- **Aluno**: Nickolas Garcia 

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay
 
# Requisitos

# Instalação

# Assets Utilizados 

# Efeitos Sonoros Utilizados

# **Desenvolvimento**


# **Movimentação **
# **Representação na Cena**

# **Script da Movimentação**
	using System.Collections;
	using System.Collections.Generic;
	using UnityEngine;

	public class NewBehaviourScript : MonoBehaviour
	{
    		public float velocidade = 1f; // Velocidade de movimento do objeto
    		public float pulo = 0.5f; // Altura do pulo do objeto


    	// Start is called before the first frame update
    	void Start()
    	{
        	Cursor.lockState = CursorLockMode.Locked; // Trava o cursor no centro da tela
        	Cursor.visible = false; // Torna o cursor invis�vel
    	}


    	// Update is called once per frame
    	void Update()
    	{
        	if (Input.GetKey(KeyCode.D)) { transform.Translate(velocidade, 0f, 0f); } // Move para a direita
        	if (Input.GetKey(KeyCode.A)) { transform.Translate(-velocidade, 0f, 0f); } // Move para a esquerda
        	if (Input.GetKey(KeyCode.S)) { transform.Translate(0.0f, 0f, -velocidade); } // Move para tr�s
        	if (Input.GetKey(KeyCode.W)) { transform.Translate(0.0f, 0f, velocidade); } // Move para frente
        	if (Input.GetKey(KeyCode.Space)) { transform.Translate(0.0f, pulo, 0.0f); } // Pula

        	bool isLeftButtonDown = Input.GetMouseButtonDown(0); // Verifica se o bot�o esquerdo do mouse foi pressionado
        	bool isRightButtonDown = Input.GetMouseButtonDown(1); // Verifica se o bot�o direito do mouse foi pressionado
        	bool isMiddleButtonDown = Input.GetMouseButtonDown(2); // Verifica se o bot�o do meio do mouse foi pressionado
        	print(isLeftButtonDown); // Imprime no console se o bot�o esquerdo do mouse foi pressionado

        	Rotacionar(); // Chama o m�todo para rotacionar o objeto
    	}


    	void Rotacionar()
    	{
        	float moveMouse = Input.GetAxis("Mouse X"); // Obt�m o movimento do mouse no eixo X
        	transform.Rotate(0f, moveMouse, 0f); // Rotaciona o objeto com base no movimento do mouse
    	}
  }

##


# **Painel de Senha**
# **Representação na Cena**

# **Script do Painel de Senha**

	using System.Collections;
	using System.Collections.Generic;
	using TMPro;
	using UnityEngine;
	using UnityEngine.UI;

	public class Senha : MonoBehaviour
	{
    		[Header("Senha")]
    		public TextMeshProUGUI telasenha; // Texto que mostra a senha inserida
    		public string senhacorreta = "1234"; // Senha correta
    		private string senhainserida = ""; // Senha inserida pelo jogador

    		[Header("Bot�es")]
    		public Button[] numberButtons; // Array de bot�es num�ricos

    		[Header("Objetos para Ativar")]
    		public GameObject txtsenhacorreta; // Mensagem de senha correta
    		public GameObject txtsenhaincorreta; // Mensagem de senha incorreta
    		public GameObject painelsenha; // Painel da senha
    		public GameObject cliqueaqui; // Mensagem para interagir com a senha
    		public GameObject porta; // Porta a ser desbloqueada



    	void Start()
    	{
        	// Adiciona um ouvinte de clique a cada bot�o num�rico
        	for (int i = 0; i < numberButtons.Length; i++)
        {
            	int number = i + 1; // Define o n�mero correspondente ao bot�o
            	numberButtons[i].onClick.AddListener(() => OnNumberButtonClick(number));
        	}
   	 }


    	void Update() { }

    		// Adiciona o n�mero clicado � senha inserida e atualiza a exibi��o
    		public void OnNumberButtonClick(int number)
    		{
        		if (senhainserida.Length < 4) // Verifica se a senha inserida tem menos de 4 d�gitos
        	{
            	senhainserida += number.ToString(); // Adiciona o n�mero � senha inserida
            	telasenha.text = senhainserida; // Atualiza o texto da senha
        	}
    }

    		// Verifica se a senha inserida est� correta e realiza a��es apropriadas
    	public void CheckPassword()
    	{
        	if (senhainserida == senhacorreta) // Verifica se a senha inserida � a correta
        	{
            	Debug.Log("Senha correta!"); // Mensagem de sucesso no console
            	txtsenhacorreta.SetActive(true); // Ativa a mensagem de senha correta
            	senhainserida = ""; // Limpa a senha inserida
            	telasenha.text = senhainserida; // Atualiza o texto da senha
            	porta.SetActive(false); // Ativa a porta
        	}

       		else
        	{
            	Debug.Log("Senha incorreta!"); // Mensagem de erro no console
            	senhainserida = ""; // Limpa a senha inserida
            	telasenha.text = senhainserida; // Atualiza o texto da senha
            	txtsenhaincorreta.SetActive(true); // Ativa a mensagem de senha incorreta
            	Invoke("TxtSenhaDesativar", 2); // Desativa a mensagem de senha incorreta ap�s 2 segundos
        	}
    	}

    		// Desativa a mensagem de senha incorreta
    	public void TxtSenhaDesativar()
    	{
        	txtsenhaincorreta.SetActive(false);
    	}

    	// Fecha o painel da senha e altera o estado do cursor
    	public void Fechar()
    	{
       		painelsenha.SetActive(false); // Desativa o painel da senha
        	Cursor.lockState = CursorLockMode.Locked; // Trava o cursor
        	Cursor.visible = false; // Torna o cursor invis�vel
    	}

    	// Ativa a mensagem de interagir com a senha e abre o painel quando a tecla F � pressionada
    	public void OnTriggerStay(Collider other)
    	{
        	if (other.gameObject.CompareTag("Player"))
        	{
            	cliqueaqui.SetActive(true);
            	Debug.Log("colidiu com player");
        	}

        	if (Input.GetKeyDown(KeyCode.F)) // Verifica se a tecla F foi pressionada
        	{
            	Cursor.lockState = CursorLockMode.None; // Destrava o cursor
            	Cursor.visible = true; // Torna o cursor vis�vel
            	painelsenha.SetActive(true); // Ativa o painel da senha
        	}
    	}

    	// Desativa a mensagem de interagir quando o jogador sai da �rea de colis�o
    	void OnTriggerExit(Collider other)
    	{
        	if (other.gameObject.CompareTag("Player"))
            	cliqueaqui.SetActive(false); // Desativa a mensagem de interagir
    	}
     }


##

# **Pichação (Habilidade)**
# **Representação na Cena**

# **Script de Pichação**
	using UnityEngine;

	public class GraffitiScript : MonoBehaviour
	{
    	Ray ray; // Declara��o do raio que ser� usado para detectar colis�es
    	Vector3 point; // Ponto na tela onde o raio ser� lan�ado

    	public Camera _camera; // Refer�ncia � c�mera principal
    	public GameObject imagePrefab; // Prefab da imagem que ser� instanciada
    	public AudioSource somGrafite; // Som que ser� tocado ao grafitar

    	public GameObject telaFimDeJogo; // Tela de fim de jogo que ser� ativada

    	private bool ContarTempoGrafite = false; // Flag para controlar o tempo de grafite
    	private float tempoGrafite = 0f; // Tempo decorrido desde o in�cio do grafite



    	void Update()
    	{
        	if (ContarTempoGrafite) // Verifica se o tempo de grafite deve ser contado
        	{
            	tempoGrafite += 1 * Time.deltaTime; // Incrementa o tempo de grafite
            	if (tempoGrafite >= 2 && tempoGrafite <= 4) // Verifica se o tempo est� entre 2 e 4 segundos
            	{
                	telaFimDeJogo.SetActive(true); // Ativa a tela de fim de jogo
                	gameObject.GetComponent<NewBehaviourScript>().enabled = true; // Habilita um novo script
            	}
        	}


        	else
        	{
            	if (Input.GetMouseButtonDown(0)) // Verifica se o bot�o do mouse foi pressionado
            	{
                	point = new Vector3(_camera.pixelWidth / 2, _camera.pixelHeight / 2, 0); // Define o ponto no centro da tela
                	ray = _camera.ScreenPointToRay(point); // Cria um raio a partir do ponto definido

                	RaycastHit hit; // Estrutura para armazenar informa��es sobre a colis�o
                	float maxDistance = 25.0f; // Dist�ncia m�xima do raio

                	if (Physics.Raycast(ray, out hit, maxDistance)) // Lan�a o raio e verifica se houve colis�o
                	{
                    	if (hit.transform.gameObject.CompareTag("predios")) // Verifica se o objeto colidido tem a tag "predios"
                    	{
                        	ContarTempoGrafite = true; // Inicia a contagem do tempo de grafite
                        	somGrafite.Play(); // Toca o som do grafite

                        	GameObject image = Instantiate(imagePrefab, hit.point, Quaternion.LookRotation(hit.normal)); // Instancia a imagem no ponto de colis�o
                        	image.transform.position += hit.normal * 0.01f; // Ajusta a posi��o da imagem para evitar sobreposi��o
                    	}
                   }	
              } 
          }
      }
    }

##

# **Mudança de Tela**
# **Representação na Cena**

# **Script de Mudança de Tela**

	using System.Collections;
	using System.Collections.Generic;
	using UnityEngine;
	using UnityEngine.SceneManagement;

	public class Derrota : MonoBehaviour
	{
    	public GameObject telaDerrota; // Refer�ncia � tela de derrota que ser� ativada


    	// Start is called before the first frame update
    	void Start()
    	{
        	// M�todo Start vazio, pode ser removido se n�o for usado
    	}

    	// Update is called once per frame
    	void Update()
    	{
        	// M�todo Update vazio, pode ser removido se n�o for usado
    	}

    	private void OnTriggerEnter(Collider other) // M�todo chamado quando outro collider entra no trigger
    	{
        	if (other.gameObject.CompareTag("Player")) // Verifica se o objeto que entrou no trigger tem a tag "Player"
        	{
            	telaDerrota.SetActive(true); // Ativa a tela de derrota
            	Cursor.lockState = CursorLockMode.None; // Desbloqueia o cursor do mouse
            	Cursor.visible = true; // Torna o cursor do mouse vis�vel
        	}
    	}

    	public void Reiniciar() // M�todo para reiniciar a cena
    	{
        	SceneManager.LoadScene("Fase4"); // Carrega a cena "Fase4"
    	}
     }

##


## **Iluminação**
