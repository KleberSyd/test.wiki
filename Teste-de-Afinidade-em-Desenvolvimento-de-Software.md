### Teste de Afinidade em Desenvolvimento de Software

#### Introdução
Este teste foi desenvolvido para ajudar você a descobrir qual área de desenvolvimento de software você mais se identifica. As áreas abordadas são: Front End, Back End, Análise de Dados e Desenvolvimento Mobile.

## Exercício 1: Front End

### Parte 1: Configuração do Ambiente

#### Passo 1: Instalação do Visual Studio Code
1. Acesse o [site oficial do Visual Studio Code](https://code.visualstudio.com/).
2. Baixe e instale a versão adequada para o seu sistema operacional (Windows, macOS, Linux).
3. Após a instalação, abra o Visual Studio Code.

#### Passo 2: Instalação do Node.js
1. Acesse o [site oficial do Node.js](https://nodejs.org/).
2. Baixe e instale a versão LTS (Long Term Support).
3. Verifique a instalação abrindo o terminal (ou Prompt de Comando) e digitando:
    ```sh
    node -v
    npm -v
    ```

#### Passo 3: Instalação de Pacotes Necessários
1. No terminal, instale o `create-react-app` para projetos React:
    ```sh
    npm install -g create-react-app
    ```

2. Para Angular, instale o Angular CLI:
    ```sh
    npm install -g @angular/cli
    ```

### Parte 2: Criando um Projeto "Hello World"

#### JavaScript Vanilla
1. Crie uma nova pasta para o projeto e abra essa pasta no Visual Studio Code.
2. Crie um arquivo `index.html` com o seguinte conteúdo:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <h1 id="hello">Hello World</h1>
        <script>
            document.getElementById('hello').innerText = 'Hello, World!';
        </script>
    </body>
    </html>
    ```

#### React
1. No terminal, navegue até a pasta onde você deseja criar o projeto e execute:
    ```sh
    npx create-react-app hello-world
    ```
2. Após a criação do projeto, navegue até a pasta do projeto e abra no Visual Studio Code:
    ```sh
    cd hello-world
    code .
    ```
3. Substitua o conteúdo de `src/App.js` por:
    ```jsx
    import React from 'react';

    const App = () => <h1>Hello, World!</h1>;

    export default App;
    ```
4. No terminal, execute:
    ```sh
    npm start
    ```

#### Angular
1. No terminal, navegue até a pasta onde você deseja criar o projeto e execute:
    ```sh
    ng new hello-world
    ```
2. Após a criação do projeto, navegue até a pasta do projeto e abra no Visual Studio Code:
    ```sh
    cd hello-world
    code .
    ```
3. Substitua o conteúdo de `src/app/app.component.html` por:
    ```html
    <h1>Hello, World!</h1>
    ```
4. No terminal, execute:
    ```sh
    ng serve
    ```

### Parte 3: Desafio

#### Desafio JavaScript Vanilla
- **Objetivo:** Crie uma página web que exibe uma lista de tarefas.
- **Requisitos:**
    - Adicione um campo de entrada de texto e um botão para adicionar novas tarefas.
    - Exiba a lista de tarefas abaixo do campo de entrada.
    - Adicione a funcionalidade de remover uma tarefa da lista.

#### Desafio React
- **Objetivo:** Crie um aplicativo de contagem de cliques.
- **Requisitos:**
    - Adicione um botão que incrementa o contador ao ser clicado.
    - Exiba o valor atual do contador.
    - Adicione um botão que reseta o contador para zero.

#### Desafio Angular
- **Objetivo:** Crie um aplicativo de exibição de dados de um usuário.
- **Requisitos:**
    - Crie um serviço que faz uma requisição HTTP para buscar dados de um usuário de uma API pública (por exemplo, [Random User API](https://randomuser.me/)).
    - Exiba os dados do usuário na página.
    - Adicione um botão para buscar e exibir um novo usuário.

### Considerações Finais
Escolha o exercício que você mais gostou de realizar e explore mais sobre essa área. Cada uma delas tem desafios e oportunidades únicas, e esperamos que este teste tenha ajudado a direcionar seu interesse em desenvolvimento de software.

Se você gostou deste formato, posso criar um PDF para facilitar a leitura e distribuição.

### Teste de Afinidade em Desenvolvimento de Software

#### Introdução
Este teste foi desenvolvido para ajudar você a descobrir qual área de desenvolvimento de software você mais se identifica. As áreas abordadas são: Front End, Back End, Análise de Dados e Desenvolvimento Mobile.

## Exercício 2: Back End

### Parte 1: Configuração do Ambiente

#### C#

##### Passo 1: Instalação do Visual Studio
1. Acesse o [site oficial do Visual Studio](https://visualstudio.microsoft.com/).
2. Baixe e instale o Visual Studio Community Edition.
3. Durante a instalação, selecione a carga de trabalho "Desenvolvimento para ASP.NET e web".

##### Passo 2: Criação do Projeto
1. Abra o Visual Studio e selecione "Criar um novo projeto".
2. Selecione "Aplicativo Web ASP.NET Core" e clique em "Avançar".
3. Configure o nome do projeto e o local e clique em "Criar".
4. Selecione o modelo "MVC" e clique em "Criar".

#### Python (Flask)

##### Passo 1: Instalação do Python
1. Acesse o [site oficial do Python](https://www.python.org/).
2. Baixe e instale a versão mais recente do Python.
3. Verifique a instalação abrindo o terminal (ou Prompt de Comando) e digitando:
    ```sh
    python --version
    ```

##### Passo 2: Instalação do Flask
1. No terminal, instale o Flask usando o pip:
    ```sh
    pip install Flask
    ```

##### Passo 3: Criação do Projeto
1. Crie uma nova pasta para o projeto e dentro dela crie um arquivo `app.py` com o seguinte conteúdo:
    ```python
    from flask import Flask, render_template

    app = Flask(__name__)

    @app.route('/')
    def index():
        return render_template('index.html')

    if __name__ == '__main__':
        app.run()
    ```
2. Crie uma pasta chamada `templates` e dentro dela um arquivo `index.html` com o seguinte conteúdo:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <h1>Hello, World!</h1>
    </body>
    </html>
    ```

##### Passo 4: Execução do Projeto
1. No terminal, navegue até a pasta do projeto e execute:
    ```sh
    python app.py
    ```
2. Abra o navegador e acesse `http://127.0.0.1:5000`.

#### Node.js (Express)

##### Passo 1: Instalação do Node.js
1. Acesse o [site oficial do Node.js](https://nodejs.org/).
2. Baixe e instale a versão LTS (Long Term Support).
3. Verifique a instalação abrindo o terminal (ou Prompt de Comando) e digitando:
    ```sh
    node -v
    npm -v
    ```

##### Passo 2: Criação do Projeto
1. Crie uma nova pasta para o projeto e dentro dela, no terminal, inicialize um novo projeto Node.js:
    ```sh
    npm init -y
    ```
2. Instale o Express:
    ```sh
    npm install express
    ```

##### Passo 3: Criação do Projeto
1. Crie um arquivo `app.js` com o seguinte conteúdo:
    ```javascript
    const express = require('express');
    const app = express();

    app.set('view engine', 'ejs');

    app.get('/', (req, res) => {
        res.render('index');
    });

    app.listen(3000, () => {
        console.log('Server is running on port 3000');
    });
    ```
2. Crie uma pasta chamada `views` e dentro dela um arquivo `index.ejs` com o seguinte conteúdo:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <h1>Hello, World!</h1>
    </body>
    </html>
    ```

##### Passo 4: Execução do Projeto
1. No terminal, navegue até a pasta do projeto e execute:
    ```sh
    node app.js
    ```
2. Abra o navegador e acesse `http://localhost:3000`.

### Parte 2: Desafio

#### Desafio C#
- **Objetivo:** Crie um sistema de gerenciamento de tarefas.
- **Requisitos:**
    - Crie um controlador que permite adicionar, listar, editar e excluir tarefas.
    - Crie as respectivas views para cada ação.

#### Desafio Python (Flask)
- **Objetivo:** Crie uma aplicação para gerenciamento de usuários.
- **Requisitos:**
    - Crie rotas para adicionar, listar, editar e excluir usuários.
    - Utilize um banco de dados SQLite para armazenar os dados.

#### Desafio Node.js (Express)
- **Objetivo:** Crie um sistema de blog simples.
- **Requisitos:**
    - Crie rotas para adicionar, listar, editar e excluir postagens.
    - Utilize um banco de dados MongoDB para armazenar os dados (pode usar o serviço MongoDB Atlas).

### Considerações Finais
Escolha o exercício que você mais gostou de realizar e explore mais sobre essa área. Cada uma delas tem desafios e oportunidades únicas, e esperamos que este teste tenha ajudado a direcionar seu interesse em desenvolvimento de software.

Se você gostou deste formato, posso criar um PDF para facilitar a leitura e distribuição.

### Teste de Afinidade em Desenvolvimento de Software

#### Introdução
Este teste foi desenvolvido para ajudar você a descobrir qual área de desenvolvimento de software você mais se identifica. As áreas abordadas são: Front End, Back End, Análise de Dados e Desenvolvimento Mobile.

## Exercício 4: Desenvolvimento Mobile

### Parte 1: Configuração do Ambiente

#### Desenvolvimento Nativo Apple (Swift)

##### Passo 1: Instalação do Xcode
1. Acesse a App Store no seu Mac.
2. Procure por "Xcode" e instale a versão mais recente.
3. Após a instalação, abra o Xcode.

##### Passo 2: Criação do Projeto
1. No Xcode, selecione "Create a new Xcode project".
2. Selecione "App" e clique em "Next".
3. Configure o nome do projeto e o identificador da organização. Certifique-se de que "Swift" está selecionado como linguagem.
4. Selecione um local para salvar o projeto e clique em "Create".

##### Passo 3: Adicionar o Código "Hello World"
1. No painel de navegação, abra o arquivo `ContentView.swift`.
2. Substitua o conteúdo por:
    ```swift
    import SwiftUI

    struct ContentView: View {
        var body: some View {
            Text("Hello, World!")
        }
    }

    @main
    struct HelloWorldApp: App {
        var body: some Scene {
            WindowGroup {
                ContentView()
            }
        }
    }
    ```

##### Passo 4: Executar o Projeto
1. Selecione um simulador de dispositivo na barra de ferramentas.
2. Clique no botão "Play" para compilar e rodar o projeto no simulador.

#### Desenvolvimento Nativo Android (Kotlin)

##### Passo 1: Instalação do Android Studio
1. Acesse o [site oficial do Android Studio](https://developer.android.com/studio).
2. Baixe e instale a versão mais recente do Android Studio.
3. Após a instalação, abra o Android Studio.

##### Passo 2: Criação do Projeto
1. No Android Studio, selecione "Start a new Android Studio project".
2. Selecione "Empty Activity" e clique em "Next".
3. Configure o nome do projeto, o pacote e a linguagem (Kotlin).
4. Selecione um local para salvar o projeto e clique em "Finish".

##### Passo 3: Adicionar o Código "Hello World"
1. No painel de navegação, abra o arquivo `MainActivity.kt` em `app/src/main/java/seu/pacote/MainActivity.kt`.
2. Substitua o conteúdo por:
    ```kotlin
    package seu.pacote

    import android.os.Bundle
    import androidx.appcompat.app.AppCompatActivity
    import kotlinx.android.synthetic.main.activity_main.*

    class MainActivity : AppCompatActivity() {
        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(R.layout.activity_main)
            helloText.text = "Hello, World!"
        }
    }
    ```
3. Abra o arquivo `activity_main.xml` em `app/src/main/res/layout/activity_main.xml` e substitua o conteúdo por:
    ```xml
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:id="@+id/helloText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello World!"
            android:layout_centerInParent="true"/>
    </RelativeLayout>
    ```

##### Passo 4: Executar o Projeto
1. Selecione um emulador ou conecte um dispositivo físico.
2. Clique no botão "Run" para compilar e rodar o projeto.

#### Desenvolvimento Multi Plataforma (Flutter)

##### Passo 1: Instalação do Flutter
1. Acesse o [site oficial do Flutter](https://flutter.dev/).
2. Siga as instruções de instalação para o seu sistema operacional.
3. Verifique a instalação abrindo o terminal e digitando:
    ```sh
    flutter --version
    ```

##### Passo 2: Configuração do Visual Studio Code
1. Abra o Visual Studio Code e instale a extensão "Flutter" e a extensão "Dart" a partir da seção de extensões.
2. No terminal, execute:
    ```sh
    flutter doctor
    ```
    e siga as instruções para corrigir quaisquer problemas encontrados.

##### Passo 3: Criação do Projeto
1. No terminal, navegue até a pasta onde você deseja criar o projeto e execute:
    ```sh
    flutter create hello_world
    ```
2. Abra a pasta do projeto no Visual Studio Code.

##### Passo 4: Adicionar o Código "Hello World"
1. No painel de navegação, abra o arquivo `lib/main.dart`.
2. Substitua o conteúdo por:
    ```dart
    import 'package:flutter/material.dart';

    void main() {
      runApp(MyApp());
    }

    class MyApp extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
        return MaterialApp(
          home: Scaffold(
            appBar: AppBar(
              title: Text('Hello World'),
            ),
            body: Center(
              child: Text('Hello, World!'),
            ),
          ),
        );
      }
    }
    ```

##### Passo 5: Executar o Projeto
1. Selecione um dispositivo no Visual Studio Code (emulador ou dispositivo físico).
2. Clique no ícone de "Play" ou use o atalho `F5` para compilar e rodar o projeto.

### Parte 2: Desafio

#### Desafio Nativo Apple (Swift)
- **Objetivo:** Crie um aplicativo de lista de tarefas.
- **Requisitos:**
    - Adicione uma lista de tarefas onde o usuário possa adicionar, editar e excluir tarefas.
    - Utilize o SwiftUI para construir a interface.

#### Desafio Nativo Android (Kotlin)
- **Objetivo:** Crie um aplicativo de notas.
- **Requisitos:**
    - Adicione uma funcionalidade onde o usuário possa criar, editar e excluir notas.
    - Salve as notas em um banco de dados local utilizando Room.

#### Desafio Multi Plataforma (Flutter)
- **Objetivo:** Crie um aplicativo de contador de passos.
- **Requisitos:**
    - Utilize um pacote Flutter (como `pedometer`) para contar os passos do usuário.
    - Exiba a contagem de passos em tempo real na tela principal.

### Considerações Finais
Escolha o exercício que você mais gostou de realizar e explore mais sobre essa área. Cada uma delas tem desafios e oportunidades únicas, e esperamos que este teste tenha ajudado a direcionar seu interesse em desenvolvimento de software.

Se você gostou deste formato, posso criar um PDF para facilitar a leitura e distribuição.

### Teste de Afinidade em Desenvolvimento de Software

#### Introdução
Este teste foi desenvolvido para ajudar você a descobrir qual área de desenvolvimento de software você mais se identifica. As áreas abordadas são: Front End, Back End, Análise de Dados e Desenvolvimento Mobile.

## Exercício 3: Análise de Dados

### Parte 1: Configuração do Ambiente

#### Python

##### Passo 1: Instalação do Python
1. Acesse o [site oficial do Python](https://www.python.org/).
2. Baixe e instale a versão mais recente do Python.
3. Verifique a instalação abrindo o terminal (ou Prompt de Comando) e digitando:
    ```sh
    python --version
    ```

##### Passo 2: Instalação das Bibliotecas Necessárias
1. No terminal, instale as bibliotecas necessárias usando o pip:
    ```sh
    pip install pandas matplotlib seaborn
    ```

##### Passo 3: Obtenção do Dataset
Para este exercício, utilizaremos um dataset público. Um excelente dataset para começar é o [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris).

1. Baixe o arquivo CSV do dataset [aqui](https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data).
2. Renomeie o arquivo para `iris.csv` e salve-o na pasta onde você criará seu script Python.

### Parte 2: Análise de Dados

#### Leitura e Análise Básica dos Dados
1. Crie um arquivo Python chamado `data_analysis.py` e adicione o seguinte código:
    ```python
    import pandas as pd

    # Leitura do arquivo CSV
    column_names = ['sepal_length', 'sepal_width', 'petal_length', 'petal_width', 'species']
    data = pd.read_csv('iris.csv', names=column_names)

    # Exibindo as primeiras linhas do dataset
    print(data.head())
    ```

##### Execução do Script
1. No terminal, navegue até a pasta do projeto e execute:
    ```sh
    python data_analysis.py
    ```

#### Visualização dos Dados
1. Adicione ao `data_analysis.py` o código para criar gráficos:
    ```python
    import matplotlib.pyplot as plt
    import seaborn as sns

    # Configuração do estilo dos gráficos
    sns.set(style='whitegrid')

    # Gráfico de dispersão
    sns.pairplot(data, hue='species')
    plt.show()

    # Gráfico de barras
    sns.barplot(x='species', y='sepal_length', data=data)
    plt.show()
    ```

### Parte 3: Desafio

#### Desafio Análise de Dados
- **Objetivo:** Realizar uma análise exploratória completa dos dados.
- **Requisitos:**
    - Calcule estatísticas descritivas (média, mediana, desvio padrão) para cada uma das características do dataset.
    - Crie gráficos que ajudem a visualizar a distribuição das características (histogramas, boxplots).
    - Investigue possíveis correlações entre as características utilizando um mapa de calor (heatmap).

### Parte 4: Solução do Desafio

1. Adicione ao `data_analysis.py` o código para calcular as estatísticas descritivas:
    ```python
    # Estatísticas descritivas
    print(data.describe())
    ```

2. Adicione ao `data_analysis.py` o código para criar os gráficos de distribuição e correlação:
    ```python
    # Histogramas
    data.hist(bins=20, figsize=(10, 8))
    plt.show()

    # Boxplots
    data.boxplot(by='species', figsize=(12, 6))
    plt.show()

    # Mapa de calor de correlação
    plt.figure(figsize=(10, 8))
    sns.heatmap(data.corr(), annot=True, cmap='coolwarm')
    plt.show()
    ```

### Considerações Finais
Escolha o exercício que você mais gostou de realizar e explore mais sobre essa área. Cada uma delas tem desafios e oportunidades únicas, e esperamos que este teste tenha ajudado a direcionar seu interesse em desenvolvimento de software.

Se você gostou deste formato, posso criar um PDF para facilitar a leitura e distribuição.