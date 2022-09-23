# TICKET MACHINE - INSPEÇÃO
## PROF. CALEBE DE PAULA BIANCHINI

# 1 Engenharia de Requisitos
> As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
> um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
> máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
> sua operação.
## 1.1 Catálogo dos Atores
| Ator | Descrição | 
| ---- | --------- | 
| Cliente | Usuário da máquina de vender bilhetes. | 

 
# 1.2 Diagrama dos Casos de Uso
![caso-de-uso](https://user-images.githubusercontent.com/53944685/191986730-dbb3d862-2d5f-453a-affc-6bf67ed951da.png)

# 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro

| Identificador | CSU01 | 
|---|---|
| Nome | Inserir dinheiro | 
| Atores | Cliente | 
| Sumário| Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda | 
| Complexidade | Médio | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor inserido é adicionado ao saldo total disponível. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.2 CSU02 – Solicitar bilhete

| Identificador | CSU02 | 
|---|---|
| Nome | Solicitar bilhete | 
| Atores | Cliente | 
| Sumário| Um único bilhete de transporte é impresso. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | Um bilhete é impresso e seu valor é debitado do saldo disponível | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.3 CSU03 – Solicitar troco

| Identificador | CSU03 | 
|---|---|
| Nome | Solicitar troco | 
| Atores | Cliente | 
| Sumário| O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

# 1.4 Protótipos
![prototipo](https://user-images.githubusercontent.com/53944685/191990729-497a9eca-e9ce-43db-a3d7-7714afa8e2c0.png)

# 2. Projeto Orientado a Objetos
## 2.1 Diagrama de Classes Principal
![diagrama-classes](https://user-images.githubusercontent.com/53944685/191991089-75340c15-2b8f-486b-beb9-346473c7797b.png)

## 2.2 Diagrama de classes de integração
![classes-interacao](https://user-images.githubusercontent.com/53944685/191991591-79e90a1b-33ef-46eb-bc53-52b0ea3243a5.png)

## 2.3 Diagrama de sequência - Inserir dinheiro
![sequencia-inserir-dinheiro](https://user-images.githubusercontent.com/53944685/191991784-aab17e71-c454-44bb-87e1-fdfa4c998542.png)

## 2.4 Diagrama de sequência - Solicitar bilhete
![sequencia-solicitar-bilhete](https://user-images.githubusercontent.com/53944685/191991960-f90c81b6-6cd3-4a34-9053-a989cbb083a2.png)

## 2.5 Diagrama de sequência - Solicitar troco
![sequencia-solicitar-troco](https://user-images.githubusercontent.com/53944685/191992070-50f0f7b3-3ff4-41ec-ac31-4eb5ce887287.png)
