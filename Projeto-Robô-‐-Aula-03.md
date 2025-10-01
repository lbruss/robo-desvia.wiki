# Guia de Soldagem dos Fios

Este guia descreve o processo de soldagem e ligação dos fios entre **baterias, motores, sensores de fim de curso** e a **chave geral**.

---

## Preparação Inicial
- O **fio negativo** de um dos suportes de bateria estava curto → foi necessário usar um **extensor** para aumentar o comprimento.  
- Os **sensores de fim de curso** foram colados na parte superior da placa, **um em cada canto**.  

---

## Lado Esquerdo
1. Soldar o **fio positivo da bateria esquerda** no **motor esquerdo**.  
2. Soldar um **fio do motor esquerdo** até o **Comum (C)** do **sensor de fim de curso direito**.  
3. Estender o **fio negativo da bateria esquerda** e soldar no **Terminal 1 (T1)** do **sensor de fim de curso direito**.  

---

## Lado Direito
1. Soldar o **fio negativo da bateria direita** no **motor direito**.  
2. Soldar o **fio do motor direito** no **Comum (C)** do **sensor de fim de curso esquerdo**.  
3. Soldar o **fio positivo da bateria direita** no **Terminal 2 (T2)** do **sensor de fim de curso direito**.  

---

## Conexões Entre Sensores
- Soldar um fio ligando **T1 do sensor direito** com **T1 do sensor esquerdo**.  
- Soldar um fio ligando **T2 do sensor direito** com **T2 do sensor esquerdo**.  
- Soldar um fio unindo o **positivo da bateria esquerda** com o **negativo da bateria direita**.  

---

## Chave Geral (Interruptor)
Foi definido:  
- **Comum (C)** → entrada principal.  
- **Terminal 2 (T2)** → saída de controle.

Conexões:  
1. Soldar um fio do **T2 da chave geral** até o **negativo do motor direito**.  
2. Soldar outro fio do **Comum da chave geral** até o **Comum (C)** do **sensor de fim de curso esquerdo** (ou seja, **comum com comum**).  

---

## Resumo Final
- Lado esquerdo → positivo da bateria no motor, negativo estendido até T1 do sensor direito.  
- Lado direito → negativo da bateria no motor, positivo da bateria no T2 do sensor direito.  
- Motores interligados aos **Comuns dos sensores opostos**.  
- Sensores interligados entre si (**T1↔T1 e T2↔T2**).  
- Baterias interligadas (**+ da esquerda com - da direita**).  
- Chave geral controla o circuito ligando **motor direito** e **sensor esquerdo**.  

