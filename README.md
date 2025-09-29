# DIO - Trilha .NET - Programação orientada a objetos
www.dio.me

## Desafio de projeto
Para este desafio, você precisará usar seus conhecimentos adquiridos no módulo de orientação a objetos, da trilha .NET da DIO.

## Contexto
Você é responsável por modelar um sistema que trabalha com celulares. Para isso, foi solicitado que você faça uma abstração de um celular e disponibilize maneiras de diferentes marcas e modelos terem seu próprio comportamento, possibilitando um maior reuso de código e usando a orientação a objetos.

## Proposta
Você precisa criar um sistema em .NET, do tipo console, mapeando uma classe abstrata e classes específicas para dois tipos de celulares: Nokia e iPhone. 
Você deve criar as suas classes de acordo com o diagrama abaixo:

![Diagrama classes](Imagens/diagrama.png)

## Regras e validações
1. A classe **Smartphone** deve ser abstrata, não permitindo instanciar e servindo apenas como modelo.
2. A classe **Nokia** e **Iphone** devem ser classes filhas de Smartphone.
3. O método **InstalarAplicativo** deve ser sobrescrito na classe Nokia e iPhone, pois ambos possuem diferentes maneiras de instalar um aplicativo.

---

## Solução Implementada ✅

O desafio foi **concluído com sucesso**! Todas as funcionalidades foram implementadas seguindo os princípios de POO.

### Estrutura do Projeto

```
📁 Models/
├── 📄 Smartphone.cs    # Classe abstrata base
├── 📄 Nokia.cs         # Classe filha Nokia
└── 📄 Iphone.cs        # Classe filha iPhone
📄 Program.cs           # Programa principal com testes
```

### Funcionalidades Implementadas

#### 🔹 Classe Abstrata Smartphone
- **Propriedades**: Numero, Modelo, IMEI, Memoria
- **Métodos concretos**: Ligar(), ReceberLigacao()
- **Método abstrato**: InstalarAplicativo() - deve ser implementado pelas classes filhas
- **Construtor**: Recebe todos os parâmetros necessários

#### 🔹 Classe Nokia (herda de Smartphone)
- Implementa o método `InstalarAplicativo()` com comportamento específico
- Construtor que chama o construtor base

#### 🔹 Classe Iphone (herda de Smartphone)  
- Implementa o método `InstalarAplicativo()` com comportamento específico
- Construtor que chama o construtor base

### Como Executar

```bash
# Clone o repositório
git clone <url-do-repositorio>

# Navegue até o diretório
cd Dio-trilha-net-poo-desafio

# Execute o projeto
dotnet run
```

### Exemplo de Saída

```
Smartphone Nokia:
Ligando...
Instalando o aplicativo "Telegram" no Nokia

Smartphone iPhone:
Recebendo ligação...
Instalando o aplicativo "Instagram" no iPhone
```

### Conceitos de POO Demonstrados

- ✅ **Abstração**: Classe Smartphone abstrata
- ✅ **Herança**: Nokia e iPhone herdam de Smartphone
- ✅ **Polimorfismo**: Cada classe tem sua implementação de InstalarAplicativo()
- ✅ **Encapsulamento**: Propriedades com get/set

### Tecnologias Utilizadas

- .NET 6.0
- C#
- Console Application

---

**Desenvolvido como parte do bootcamp .NET da Digital Innovation One (DIO)**