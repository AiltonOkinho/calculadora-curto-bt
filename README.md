# ⚡ Calculadora Completa de Curto-Circuito em Baixa Tensão (ABNT NBR 5410)

Aplicação web interativa desenvolvida para dimensionamento elétrico em baixa tensão, permitindo o cálculo rápido e preciso de correntes de curto-circuito presumidas em cascata e a verificação de disparo magnético no fim da linha.

🔗 **Acesse a calculadora online:** [https://github.io](https://github.io)

---

## 🚀 Funcionalidades

* **Dimensionamento do Transformador:** Cálculo automático da corrente nominal ($I_n$) e da corrente de curto-circuito trifásica simétrica nos bornes secundários ($I_{k0}$).
* **Cálculo em Cascata ($I_k$ Máximo):** Adição dinâmica de múltiplos trechos em série (Trafo → QGBT → Quadros de Distribuição → Circuitos Terminais), considerando a atenuação provocada pelos condutores de cobre ($\rho = 22,4\text{ m}\Omega\cdot\text{mm}^2/\text{m}$).
* **Especificação de Proteção ($I_{cu}$):** Indicação automática da capacidade nominal mínima de interrupção em curto-circuito dos disjuntores em cada ponto da instalação.
* **Verificação de Fim de Linha ($I_{mín}$ Fase-Neutro):** Cálculo da resistência acumulada do percurso (ida + volta) e da corrente de curto-circuito mínima fase-neutro ($I = U_0 / R_{total}$) para validação da atuação magnética instantânea.
* **Exportação de Memorial de Cálculo em PDF:** Geração de relatório técnico limpo em formato A4 pronto para impressão, assinatura e anexação em projetos elétricos.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 / CSS3** (Interface responsiva e estilização dedicada `@media print` para memoriais técnicos)
* **JavaScript (ES6+)** (Motor de cálculo analítico em tempo real sem dependências externas)

---

## 👨‍💼 Autor

**Ailton Souza dos Santos**  
Engenharia Elétrica • Segurança do Trabalho • Projetos e Infraestrutura
