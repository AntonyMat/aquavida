# AquaVida — simulador do MVP

Protótipo digital do **AquaVida**, sistema residencial de filtragem, desinfecção UV-C e monitoramento da água
(disciplina Ciência, Tecnologia e Sociedade — UFMA, Grupo 5).

O site simula a lógica de controle descrita no relatório: sensores de turbidez, vazão e TDS, reator UV-C,
válvula solenoide normalmente fechada e Arduino UNO com LCD 1602.

- **Simulador:** roteiro guiado com 7 cenários (setas ← → ou passador de slides) e controle manual.
- **Testes:** os 12 casos da seção 2.6 rodando na mesma função de controle (12/12).
- **Dimensionamento:** calculadora de demanda, perdas de carga, energia e custos com as premissas do relatório.

Página estática única (`index.html`), sem build. Para rodar localmente basta abrir o arquivo no navegador.

> Prova de conceito: as entradas são idealizadas e a simulação não comprova dose UV nem potabilidade,
> que exigem análises laboratoriais (Portaria GM/MS nº 888/2021).
