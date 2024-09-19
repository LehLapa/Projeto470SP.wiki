# Desenvolvimento Fase: Estação da Luz 

Nessa wiki iremos abordar como foi realizada toda a produção da cena, dentre: mecâncias, funcionalidades, movimentações e etc. Desenvolvido na Game Engine Unity, o jogador deverá explorar todo o ambiente prestando bastante atenção, encontrar o painel de senhas e digitar quantas cruzes encontrou pelo cenário. Após isso, as barreiras de teias deixadas pelos policiais caem, seguindo, o jogador precisa efetuar o parkour e chegar a Catedral da Sé, seu pichando sua arte na mesma. Muita cautela ao percorrer pelo parkour, se cair, você será redirecionado ao inicio da fase novamente!

# Integrantes 

- **Aluno**: Carlos Alarcon

- **Aluno**: Nickolas Garcia Franco Avelino Lopes

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay
 
O link a seguir, irá encaminha-lo para o Google Drive, ao qual possui a Gameplay Finalizada com personagem jogável, cenário, efeitos especiais/habilidade e efeitos sonoros.

Clique aqui para assistir à gameplay: [Gameplay Completa](https://drive.google.com/file/d/1IYOtJZ5YlL5SOwVdlDrjwO5vA0kyItyt/view?usp=sharing)

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: **2023.2.11f1**
# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive: [Acesso ao Jogo](https://drive.google.com/file/d/1B-_Pwpz3PCaL5Wewfl3UNM6ivMcfDBZ7/view?usp=sharing)

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados 

A modelagem da Catedral da Sé foi elaborada por Carlos Alarcon

**Unity Asset Store** 

![image](https://github.com/user-attachments/assets/df3990f2-fe2c-4fbb-a2ac-a460fe069062)

# Efeitos Sonoros Utilizados

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Spray Paint Sound Effect](https://www.youtube.com/watch?v=o0OjLB2A0VQ) (Audio ao usar a habilidade)


# **Desenvolvimento**

A seguir, vamos abordar como foi todo o processo detalhado de desenvolvimento da cena representada abaixo.

![image](https://github.com/user-attachments/assets/4d04238a-a48c-4f01-b9b6-800e72d6a6e7)

# **Movimentação**

Outro fator importante é a movimentação, utilizamos as teclas W, A, S, D.
- **Tecla W**: Pressione para mover o personagem para a frente.
- **Tecla A**: Pressione para mover o personagem para a esquerda.
- **Tecla S**: Pressione para mover o personagem para trás.
- **Tecla D**: Pressione para mover o personagem para a direita.
- **Barra de Espaço:** Pressione para pular.

Além disso, ele rotaciona o objeto conforme o movimento do mouse e bloqueia o cursor no centro da tela, detectando se os cliques foram pressionados pelo Botão Mouse (0)

# **Representação na Cena**

https://github.com/user-attachments/assets/e0b306c6-c792-4f04-b330-7449be399e26

# **Script da Movimentação**

<img height="410" width="460" src="https://github.com/user-attachments/assets/3b928ea9-3ef5-40f8-a7a4-6629a376348e">
<img height="400" width="470" src="https://github.com/user-attachments/assets/e9d1b187-f608-443b-9b4e-1149f5db8883">


>
>	   using System.Collections;
>	   using System.Collections.Generic;
>	   using UnityEngine;
>


>	    public class NewBehaviourScript : MonoBehaviour
>	    {
>    		  public float velocidade = 1f; // Velocidade de movimento do objeto
>    		  public float pulo = 0.5f; // Altura do pulo do objeto


>    	// Start is called before the first frame update
>    	void Start()
>    	{
>        	Cursor.lockState = CursorLockMode.Locked; // Trava o cursor no centro da tela
>        	Cursor.visible = false; // Torna o cursor invisível
>    	}


>    	// Update is called once per frame
>    	void Update()
>    	{
>        	if (Input.GetKey(KeyCode.D)) { transform.Translate(velocidade, 0f, 0f); } // Move para a direita
>        	if (Input.GetKey(KeyCode.A)) { transform.Translate(-velocidade, 0f, 0f); } // Move para a esquerda
>        	if (Input.GetKey(KeyCode.S)) { transform.Translate(0.0f, 0f, -velocidade); } // Move para trás
>        	if (Input.GetKey(KeyCode.W)) { transform.Translate(0.0f, 0f, velocidade); } // Move para frente
>        	if (Input.GetKey(KeyCode.Space)) { transform.Translate(0.0f, pulo, 0.0f); } // Pula
>
>        	bool isLeftButtonDown = Input.GetMouseButtonDown(0); // Verifica se o botão esquerdo do mouse foi pressionado
>        	bool isRightButtonDown = Input.GetMouseButtonDown(1); // Verifica se o botão direito do mouse foi pressionado
>        	bool isMiddleButtonDown = Input.GetMouseButtonDown(2); // Verifica se o botão do meio do mouse foi pressionado
>        	print(isLeftButtonDown); // Imprime no console se o botão esquerdo do mouse foi pressionado
>
>        	Rotacionar(); // Chama o método para rotacionar o objeto
>    	}


>    	void Rotacionar()
>    	{
>        	float moveMouse = Input.GetAxis("Mouse X"); // Obtém o movimento do mouse no eixo X
>        	transform.Rotate(0f, moveMouse, 0f); // Rotaciona o objeto com base no movimento do mouse
>    	}
>     }

##

# **Painel de Senha**

O painel de senha está localizado na árvore, ao lado da grande teia principal. O jogador deverá contar quantas cruzes estão espalhadas pelo mapa, e de maneira unitária, digitar o valor em sequencia crescente para desbloquear todas as teias que fazem as barreiras.

# **Representação na Cena**

https://github.com/user-attachments/assets/11824315-0adc-4bdb-999f-193b7917810a

# **Script do Painel de Senha**

Esse script é responsável por controlar um painel de senha, onde o jogador insere números. Ele verifica se a senha digitada está correta, ativando a porta quando a senha for válida e mostrando mensagens de feedback.

>	   using System.Collections;
>	   using System.Collections.Generic;
>	   using TMPro;
>	   using UnityEngine;
>	   using UnityEngine.UI;


>	    public class Senha : MonoBehaviour
>	  {
>    		[Header("Senha")]
>    		public TextMeshProUGUI telasenha; // Texto que mostra a senha inserida
>    		public string senhacorreta = "1234"; // Senha correta
>    		private string senhainserida = ""; // Senha inserida pelo jogador
>
>    		[Header("Botões")]
>    		public Button[] numberButtons; // Array de botões numéricos
>
>    		[Header("Objetos para Ativar")]
>    		public GameObject txtsenhacorreta; // Mensagem de senha correta
>    		public GameObject txtsenhaincorreta; // Mensagem de senha incorreta
>    		public GameObject painelsenha; // Painel da senha
>    		public GameObject cliqueaqui; // Mensagem para interagir com a senha
>    		public GameObject porta; // Porta a ser desbloqueada
>


>    	void Start()
>    	{
>        	// Adiciona um ouvinte de clique a cada botão numérico
>        	for (int i = 0; i < numberButtons.Length; i++)
>        	{
>            	int number = i + 1; // Define o número correspondente ao botão
>            	numberButtons[i].onClick.AddListener(() => OnNumberButtonClick(number));
>        	}
>   	 }
>

>    	void Update() { }
>
>    		// Adiciona o número clicado à senha inserida e atualiza a exibição
>    		public void OnNumberButtonClick(int number)
>    		{
>        		if (senhainserida.Length < 4) // Verifica se a senha inserida tem menos de 4 dígitos
>        		{
>            	senhainserida += number.ToString(); // Adiciona o número à senha inserida
>            	telasenha.text = senhainserida; // Atualiza o texto da senha
>        		}
>    		}
>
>    		// Verifica se a senha inserida está correta e realiza ações apropriadas
>    	public void CheckPassword()
>    	{
>        	if (senhainserida == senhacorreta) // Verifica se a senha inserida é a correta
>        	{
>            	Debug.Log("Senha correta!"); // Mensagem de sucesso no console
>            	txtsenhacorreta.SetActive(true); // Ativa a mensagem de senha correta
>            	senhainserida = ""; // Limpa a senha inserida
>            	telasenha.text = senhainserida; // Atualiza o texto da senha
>            	porta.SetActive(false); // Abre a porta
>        	}
>        	else
>        	{
>            	Debug.Log("Senha incorreta!"); // Mensagem de erro no console
>            	senhainserida = ""; // Limpa a senha inserida
>            	telasenha.text = senhainserida; // Atualiza o texto da senha
>            	txtsenhaincorreta.SetActive(true); // Ativa a mensagem de senha incorreta
>            	Invoke("TxtSenhaDesativar", 2); // Desativa a mensagem de senha incorreta após 2 segundos
>        	}
>    	}

>    		// Desativa a mensagem de senha incorreta
>    	public void TxtSenhaDesativar()
>    	{
>        	txtsenhaincorreta.SetActive(false);
>    	}


>    	// Fecha o painel da senha e altera o estado do cursor
>    	public void Fechar()
>    	{
>        	painelsenha.SetActive(false); // Desativa o painel da senha
>        	Cursor.lockState = CursorLockMode.Locked; // Trava o cursor
>        	Cursor.visible = false; // Torna o cursor invisível
>    	}

>    	// Ativa a mensagem de interagir com a senha e abre o painel quando a tecla F é pressionada
>    	public void OnTriggerStay(Collider other)
>    	{
>        	if (other.gameObject.CompareTag("Player"))
>        	{
>            	cliqueaqui.SetActive(true);
>            	Debug.Log("colidiu com player");
>        	}
>
>        	if (Input.GetKeyDown(KeyCode.F)) // Verifica se a tecla F foi pressionada
>        	{
>            	Cursor.lockState = CursorLockMode.None; // Destrava o cursor
>            	Cursor.visible = true; // Torna o cursor visível
>            	painelsenha.SetActive(true); // Ativa o painel da senha
>        	}
>    	}

>    	// Desativa a mensagem de interagir quando o jogador sai da área de colisão
>    	void OnTriggerExit(Collider other)
>    	{
>        	if (other.gameObject.CompareTag("Player"))
>            	cliqueaqui.SetActive(false); // Desativa a mensagem de interagir
>    	}
>     }
>

##

# **Pichação (Habilidade)**

Como em todo o projeto, o grafite é a habilidade do nosso protagonista, deixar sua marca espalhada pelo cenário. Nessa cena, ele devera efetuar o parkour pelas pedras, chegar a Catedral da Sé e concluir apenas 1 (um) grafite para concluir a fase. Diferentemente das  outras cenas, o jogador não está sobre situação de perigo, então pode se atentar a concluir a exploração e pulos em obstáculos. O pichação é feita pelo click do botão Esquerdo do Mouse (0).

# **Representação na Cena**

https://github.com/user-attachments/assets/34b8ad1b-02a5-4315-95ca-b3af707e6903

# **Script de Pichação**

Esse script permite que o jogador faça "pichações" no cenário ao clicar com o mouse. Ele projeta um raio para detectar onde o jogador está mirando e, se acertar um objeto com a tag "prédios", cria uma imagem de grafite no local, enquanto toca um som. O script também controla uma tela de fim de jogo após um certo tempo de pichação.


>	    using UnityEngine;

>	    public class GraffitiScript : MonoBehaviour
>	   {
>    	Ray ray; // Declaração do raio que será usado para detectar colisões
>    	Vector3 point; // Ponto na tela onde o raio será lançado
>
>    	public Camera _camera; // Referência à câmera principal
>    	public GameObject imagePrefab; // Prefab da imagem que será instanciada
>    	public AudioSource somGrafite; // Som que será tocado ao grafitar
>
>    	public GameObject telaFimDeJogo; // Tela de fim de jogo que será ativada
>
>    	private bool ContarTempoGrafite = false; // Flag para controlar o tempo de grafite
>    	private float tempoGrafite = 0f; // Tempo decorrido desde o início do grafite
>


>   	void Update()
>    	{
>        	if (ContarTempoGrafite) // Verifica se o tempo de grafite deve ser contado
>        	{
>            	tempoGrafite += 1 * Time.deltaTime; // Incrementa o tempo de grafite
>            	if (tempoGrafite >= 2 && tempoGrafite <= 4) // Verifica se o tempo está entre 2 e 4 segundos
>            	{
>                	telaFimDeJogo.SetActive(true); // Ativa a tela de fim de jogo
>                	gameObject.GetComponent<NewBehaviourScript>().enabled = true; // Habilita um novo script
>            	}
>        	}
>
>
>        	else
>        	{
>            	if (Input.GetMouseButtonDown(0)) // Verifica se o botão do mouse foi pressionado
>            	{
>                	point = new Vector3(_camera.pixelWidth / 2, _camera.pixelHeight / 2, 0); // Define o ponto no centro da tela
>                	ray = _camera.ScreenPointToRay(point); // Cria um raio a partir do ponto definido
>
>                	RaycastHit hit; // Estrutura para armazenar informações sobre a colisão
>                	float maxDistance = 25.0f; // Distância máxima do raio
>
>                	if (Physics.Raycast(ray, out hit, maxDistance)) // Lança o raio e verifica se houve colisão
>                	{
>                    	if (hit.transform.gameObject.CompareTag("predios")) // Verifica se o objeto colidido tem a tag "predios"
>                    	{
>                        	ContarTempoGrafite = true; // Inicia a contagem do tempo de grafite
>                        	somGrafite.Play(); // Toca o som do grafite
>
>                        	GameObject image = Instantiate(imagePrefab, hit.point, Quaternion.LookRotation(hit.normal)); // Instancia a imagem no ponto de colisão
>                        	image.transform.position += hit.normal * 0.01f; // Ajusta a posição da imagem para evitar sobreposição
>                    	}
>                    }	
>            	} 
>           }
>    	 }
>     }
>

##

# **Mudança de Tela**

A mudança de tela ocorre de duas maneiras, sendo elas: Vitória e Derrota. Ao cair do mapa efetuando o parkour, o jogador é direcionado a tela de derrota, e com o click do mouse no botão Reiniciar, é levado para o inicio do jogo novamente. 

Para a vitória, o jogador deve efetuar o puzzel, chegar ao ponto mais alto onde está a Catedral da Sé, e assim de maneira simples, após alguns segundos é redirecionado para a tela de vitória.

# **Representação na Cena**

### **Derrota** 

![image](https://github.com/user-attachments/assets/d9acf8ad-6967-4712-b326-1beab19d526c)

### **Vitória**

![image](https://github.com/user-attachments/assets/dc6672ca-2cb4-4b7b-aa89-f15a719214f7)

# **Script de Mudança de Tela e Botão 'Reiniciar'**

Esse script é ativado quando o jogador colide com um objeto específico (tela de Derrota). Ele exibe uma tela de derrota, desbloqueia o cursor e, ao chamar a função de reiniciar, recarrega a cena do jogo.

>	     using System.Collections;
>	     using System.Collections.Generic;
>	     using UnityEngine;
>	     using UnityEngine.SceneManagement;
>
>	    public class Derrota : MonoBehaviour
>	    {
>    	    public GameObject telaDerrota; // Referência à tela de derrota que será ativada
>

>    	// Start is called before the first frame update
>    	void Start()
>    	{
>        	// Método Start vazio, pode ser removido se não for usado
>    	}

>    	// Update is called once per frame
>    	void Update()
>    	{
>        	// Método Update vazio, pode ser removido se não for usado
>    	}
>
>    	private void OnTriggerEnter(Collider other) // Método chamado quando outro collider entra no trigger
>    	{
>        	if (other.gameObject.CompareTag("Player")) // Verifica se o objeto que entrou no trigger tem a tag "Player"
>        	{
>            	telaDerrota.SetActive(true); // Ativa a tela de derrota
>            	Cursor.lockState = CursorLockMode.None; // Desbloqueia o cursor do mouse
>            	Cursor.visible = true; // Torna o cursor do mouse visível
>        	}
>    	}

>    	 public void Reiniciar() // Método para reiniciar a cena
>    	 { 
>        	SceneManager.LoadScene("Fase4"); // Carrega a cena "Fase4"
>    	 }
>     }


##

## **Iluminação**

### **Representação na Cena**

Para a iluminação, foi utilizada a Directional Light (Luz Direcional) representando o sol e sua posição gera sombras e mais detalhamento na cena.

![image](https://github.com/user-attachments/assets/1640714d-f812-4112-ad8e-2c320251cc41)
