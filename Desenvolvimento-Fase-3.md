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

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RotacaoCamera : MonoBehaviour
{
    private float rotacaoY;

    public Transform alvo;
    public Transform posicaoCamera;
    public float ajusteCamera;

    private RaycastHit hit;
    private Vector3 initialPosition;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        float movimentoMouseY = Input.GetAxis("Mouse Y");
        rotacaoY += movimentoMouseY;
        rotacaoY = Mathf.Clamp(rotacaoY, -30, 30);
        transform.localEulerAngles = new Vector3(-rotacaoY, 0f, 0f);

        // Ajustar camera se colidir com algum objeto

        if (Physics.Linecast(alvo.position, transform.position, out hit))
        {
            transform.position = hit.point + transform.forward * ajusteCamera;
        }
        else
        {
            transform.position = Vector3.Lerp(transform.position, posicaoCamera.position, Time.deltaTime);
        }
    }
}
# **Movimentação**
# **Representação na Cena**

# **Script de Movimentação**

# **Coleta de Ossos**
# **Representação na Cena**

# **Script Coleta de Ossos**

# **Policiais**
# **Representação na Cena**

# **Script Policiais**

# **Mecânica Stealth - Visão Policiais**
# **Representação na Cena**

# **Script Visão Policiais**

# **Pichação (Habilidade)**
# **Representação na Cena**

# **Script de Pichação**

# **Mudança de Cena - Fim Fase**
# **Representação na Cena**

# **Script Mudança de Cena**

# **Reiniciar**
# **Representação na Cena**

# **Script Botão de Reiniciar**

## **Iluminação**
