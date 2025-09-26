# Planejamento da Implementação da Animação

## ODS trabalhada: 
3 – Saúde e Bem-estar (Garantir o acesso à saúde de qualidade e promover o bem-estar para todos, em todas as idades) uma vez que aborda a conscientização sobre vacinação e prevenção


## Classes principais:

### Pessoa (classe base)
Atributos: nome, idade, vacinado (0,1:boolean)
Métodos: falar(), andar(), receberVacina(), aplicarVacina()
Encapsulamento: atributos privados acessados por getters/setters

### Criança (subclasse de Pessoa) 
Métodos: imaginarTransformacao(), correr(), chorar()

### Cachorro
Atributos: nome, raça, vacinado.
Métodos: morder(Pessoa), receberVacina()

### Enfermeira (subclasse de Pessoa)
Métodos: aplicarVacina(Pessoa), fazerConsulta()

### Veterinária (subclasse de Pessoa)
Métodos: aplicarVacina(Cachorro), fazerConsulta()

### Lobisomem 
Atributos: nome, corPelagem
Métodos: uivar(), falar(), andarFeitoLobo()

### Vacina
Atributos: tipo, validade
Métodos: estimulaImunidade(Pessoa), estimulaImunidade(Animal)
Persistência: altera o estado vacinado para true.


## Papel:
### João (criança): é o protagonista que será mordido e irá gerar conscientização sobre a vacinação contra a raiva
### Lucas (criança): amigo que acaba assustando João com a situação, porém o acompanha no hospital
Cachorro: morder João
### Enfermeira: orienta e conscientiza João, além de vaciná-lo
### Veterinária: futuramente irá vacinar o cachorro
### Lobisomem: representa o medo imaginário de João, consequência da sua falta de prevenção
## Relacionamentos:
### Herança: Criança, Enfermeira e Veterinária de Pessoa
### Dependência: Vacina depende da Enfermeira e Veterinária para ser aplicada
### Associação: Enfermeira aplica Vacina em Pessoa assim como uma Veterinária  aplica Vacina em um Animal


## Aplicação dos Conceitos de OO:
### Encapsulamento
Atributos privados (nome, idade, vacinado)
Métodos públicos controlam acesso e alteração
### Herança
Criança, Enfermeira e Veterinária  herdam de Pessoa
Reutilização dos atributos e métodos básicos (nome, idade, falar, andar)
### Polimorfismo
Método aplicarVacina() funciona para Pessoa e Animal, pois há um overriding nas classes Enfermeira e Veterinária respectivamente
### Modularização
Classes independentes tendo responsabilidades únicas
### Concorrência
Joãozinho imagina a transformação enquanto o cachorro corre e crianças brincam em paralelo
### Persistência de Estado
Após aplicarVacina(), o atributo vacinado = true permanece no objeto


## Etapas da Implementação
### Modelagem inicial 
Discussão de ideias
Desenvolver StoryBoard
Definir classes no Alice com atributos e métodos
Criar objetos (Joãozinho, Cachorro, Veterinária, Vacina, Lobisomem)
Desenhar cenário base (praça, floresta imaginária, hospital, festival)
### Implementação da lógica
Implementar métodos de interação (morder, tomarVacina, uivar)
Configurar herança e polimorfismo
### Animações concorrentes
Crianças brincando enquanto o cachorro corre e Joãozinho imaginando transformação (animação paralela).
### Persistência e fluxo da narrativa
Estado vacinado = false no início, porém, ao aplicarVacina, o estado é alterado para true. E se vacinado = true, então a há um final feliz