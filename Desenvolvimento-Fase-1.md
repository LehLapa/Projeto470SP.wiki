# Desenvolvimento Fase: Estação da Luz 

Nessa wiki iremos abordar como foi realizada toda a produção da cena, dentre: mecâncias, funcionalidades, movimentações e etc. Criado na Game Engine Unity, o player deverá atravessar todo o fluxo de personagens sem ser empurrado no vão da plataforma, ao atravessar, é preciso passar pelos trens e chegar no checkpoint representado com efeitos, o personagem jogável também possui a habilidade de pichar na cena. 
(Lembrando que todas as mecânicas estão funcionando, não foi aplicado as modelagens corretas dos personagens até o momento)

# Integrantes

- **Aluno**: Filipe Custodio Gonçalves

- **Aluna**: Letícia da Lapa Silva

**Cursando**: ETEC Professor Basilídes de Godoy - Ensino Médio Integrado ao Curso Técnico de Programação de Jogos Digitais. 3ºA/2024

# Video Gameplay 
O link a seguir, irá encaminha-lo para o Google Drive, ao qual possui a Gameplay Finalizada com personagem jogável, cenário, efeitos especiais/habilidade e sonoros.

Clique aqui para assistir à gameplay: [Gameplay Completa](https://drive.google.com/file/d/1k5Xp1sPv5m3Pp9yMGQaagu02wVw-Clc6/view)

# Requisitos

Para analisar e avaliar essa cena, é preciso a Game Engine Unity com a seguinte versão: **2023.2.11f1**

# Instalação

1. Clonar o projeto (Pasta está zipada para preservação do Projeto construído na Unity. Possuindo Scripts no C#, Projeto da Unity e imagem referente a pichação.

Link irá redirecioná-lo para pasta no Drive: [Acesso ao Jogo](https://drive.google.com/drive/folders/1kh5m8shLBmdRZWtMXDfCwpAK9EZHKf19?usp=sharing)

2. Instalar, descompactar e abrir o projeto no Unity.

# Assets Utilizados 
Para a criação desse projeto, toda a estrutura (paredes, chão) foram utilizados formas já presentes na Unity. 

**Unity Asset Store:**

![image](https://github.com/LehLapa/Projeto470SP/assets/128638269/4c71649b-9fee-4b6e-ab76-a71b26002a07)

**CgTrader:**

<img height="200" src="https://github.com/LehLapa/Projeto470SP/assets/128638269/951bba71-e64d-4e43-92d8-810cc393aee3">

# Efeitos Sonoros Utilizados

**Link a seguir** irá redirecioná-lo para a plataforma Youtube. 

- [Ao Desembarcar Cuidado Com o Vão Entre o Trem e a Plataforma](https://www.youtube.com/watch?v=eEcvFEb1Y6c) (Audio Inicial)

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [People Screaming - Sound Effect](https://www.youtube.com/watch?v=yc-3anmzghk) (Audio ao cair no vão)

**Link a seguir** irá redirecioná-lo para a plataforma Youtube.

- [Spray Paint Sound Effect](https://www.youtube.com/watch?v=o0OjLB2A0VQ) (Audio ao usar a habilidade)

# Desenvolvimento
A seguir, vamos abordar como foi todo o **processo detalhado de desenvolvimento** da cena representada abaixo.

![image](https://github.com/LehLapa/Projeto470SP/assets/128638269/76bd06e7-707a-4299-a142-a734246e6e67)

## Câmera
### Representação na Cena

https://github.com/LehLapa/Projeto470SP/assets/128638269/7cbad54c-760e-46a8-849c-958f8b0208e5

## Script
<img height="410" width="450" src="https://github.com/LehLapa/Projeto470SP/assets/128638269/de319bd1-bb13-4334-8a22-8657a972472d">
<img height="400" width="350" src="https://github.com/LehLapa/Projeto470SP/assets/128638269/b979029d-18d0-4fd1-9637-9219baf83d5e">


>      using System.Collections;
>      using System.Collections.Generic;
>      using System.Diagnostics;
>      using Unity.Mathematics;
>      using Unity.VisualScripting;
>      using UnityEngine;
>      using UnityEngine.SocialPlatforms.GameCenter;
>      using UnityEngine.UIElements;

>      public class POV : MonoBehaviour
>      {
>     public Transform player; // posição do jogador
>     public float dPlayer; // distancia da posição ao jogador
>     public float vPov; // velocidade da camera
>     public float alturaCam; // altura da camera
>     public Vector3 axis; // eixo
>     public Vector3 sDesejado;
>     public Vector3 posAtual; // posição atual

>     void Start()
>     {
>         axis = Vector3.up;
>         transform.position = new Vector3(transform.position.x, player.position.y + 4f, transform.position.z);
>     }

>     void FixedUpdate(){
>         transform.position = (transform.position - player.position).normalized * dPlayer + player.position; // deifine a posição em relação ao sarue
>         posAtual = transform.position;
>         alturaCam = player.position.y + 4f;
>     }

>     void Update()
>     {
>
>         transform.position = new Vector3(posAtual.x, alturaCam,posAtual.z); // matém a autura da camera
>         vPov = Input.GetAxis("Mouse X") * 40; // define a velocidade da camera
>
>         transform.RotateAround(player.position, axis, vPov * Time.deltaTime);// rotaciona a camera ao redor do boneco com o mouse
>         if (vPov < 0)
>         {
>             vPov = vPov * -1; // inverte o sentindo da camera
>         }
>
>         sDesejado = (transform.position - player.position).normalized * dPlayer + player.position;
>     }
>  }
>

## 

## Movimentação
### Representação na Cena

https://github.com/LehLapa/Projeto470SP/assets/128638269/c707c7b5-8cc2-43d6-b964-776ac638f03d

## Script

> 		using System.Collections;
> 		using System.Collections.Generic;
> 		using System.Globalization;
> 		using System.Numerics;
> 		using System.Runtime.CompilerServices;
> 		using NUnit.Framework.Constraints;
> 		using Unity.Cinemachine;
> 		using Unity.Mathematics;
> 		using Unity.VisualScripting;
> 		using UnityEditor.Callbacks;
> 		using UnityEngine;
> 		using UnityEngine.AI;
> 		using static UnityEditor.PlayerSettings;
> 		using UnityEngine.SceneManagement;
> 		using TMPro;


> 	public class Sarue : MonoBehaviour
> 	{
>
> 		public float vel; // velocidade de movimento
> 	    public float mouseVel; // velocidade do mouse
>
> 		public float fPulo; // força do pulo
> 		public bool noChao;// verifica se o boneco está no chão
> 		public bool pichar; // verifica se pode pichar
>
> 	    public Ray raio; // raio do raycast
> 	    public RaycastHit hit; // objeto que o raio acertou
>
> 		public UnityEngine.Vector3 pulo; // vector3 do pulo
> 		public Rigidbody rb; // elemento Rigidbody
>
> 	    public Transform cam; // variavel da posição da camera
> 		public Camera pov; // variavel da camera	

> 		void Start()
> 		{
> 			noChao = true;
> 			pichar = false;
> 			rb = GetComponent<Rigidbody>();
> 			Cursor.lockState = CursorLockMode.Locked;
> 		}

>   	  void Update(){
> 			// Rotaciona para a direção que a camera aponta
> 			if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S))
>       	  {
> 				transform.rotation = cam.rotation;
> 			}
> 			// Pula ao apertar o espaço
>      	   if (Input.GetKeyDown(KeyCode.Space) && noChao == true)
>       	  {
>            	 rb.AddForce(pulo * fPulo, ForceMode.Impulse);
>             	noChao = false;
>       	  }
> 			// Identifica se o boneco está no chão
> 			if (Physics.Raycast(transform.position, transform.TransformDirection(UnityEngine.Vector3.down), out hit, 5))
>   	      {
>    	         Debug.DrawRay(transform.position, transform.TransformDirection(UnityEngine.Vector3.down) * hit.distance, Color.yellow);
> 				noChao = true;
>    	     }else{
> 				noChao = false;
> 			}
>  	   }	

> 		void LateUpdate()
> 	    {
> 			// Andar
> 			if(Input.GetKey(KeyCode.D)){
> 				transform.Translate(vel,0,0);
> 			}else if(Input.GetKey(KeyCode.A)){
> 				transform.Translate(-vel,0,0);
> 			}
> 			if(Input.GetKey(KeyCode.W)){
> 				transform.Translate(0,0,vel);
> 			}else if(Input.GetKey(KeyCode.S)){
> 				transform.Translate(0,0,-vel);
> 			}
>   	  }


## Criação do Fluxo de Trabalhadores (Bichos Preguiças)
### Representação na Cena

https://github.com/LehLapa/Projeto470SP/assets/128638269/6231f188-f862-42cb-8243-5918b9900804

## Script

## Criação do Vão
### Representação na Cena
https://github.com/LehLapa/Projeto470SP/assets/128638269/1f5e0a90-e20e-4b33-8e7a-8539d9723c40

## Mudança de Cena 
### Game Over 
Ao cair no vão, é apresentado ao jogador a opção de "reiniciar" e "sair" do jogo.

![image](https://github.com/LehLapa/Projeto470SP/assets/128638269/d149ca18-3a4b-404b-ac45-9eecf3dc65c4)


## Script

## Pichação (Habilidade)
### Representação na Cena

https://github.com/LehLapa/Projeto470SP/assets/128638269/d9c5936a-41aa-4017-8075-67b19f9e855f

## Script

## Fase Finalizada
### Representação na Cena

https://github.com/LehLapa/Projeto470SP/assets/128638269/954d6391-bea4-4b4b-b894-d1202c60216b

## Script
<img height="500" src="https://github.com/LehLapa/Projeto470SP/assets/128638269/60c68d69-6852-41d9-a070-7a16d133905d">

## Iluminação
Em nosso projeto, antes da solidificação da cena no Unity, foi realizado uma pesquisa para estudar e definir os tipos de iluminações, finalidades, principais métodos e parâmetros para compor a cena com mais objetividade e atenção.

- O link a seguir irá te redirecionar para a documentação ao qual foi realizada a pesquisa: [Documento de Iluminação](https://docs.google.com/document/d/1zJkxd1ORheMdgsH90iQ9beTU6a5DYISYVzf8br-QaS0/edit?usp=sharing)

<img height="500" width="950" src="https://github.com/LehLapa/Projeto470SP/assets/128638269/00927101-3212-4e78-b727-93e2fc503797">

