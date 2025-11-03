# ⚙️ Requisitos Não Funcionais

---

## ⚡ RNF01 - PERFORMANCE

**RNF01.1 - Tempo de Resposta**  
O sistema deve responder em até **2 segundos** para qualquer operação.  
**Critério:** Adicionar matéria, calcular horas, gerar cronograma ≤ 2s  
**Justificativa:** Garantir fluidez e boa experiência de uso.

**RNF01.2 - Cálculo de Distribuição de Horas**  
Recálculo das 66.5h semanais deve ser instantâneo (≤ 500ms).  
**Justificativa:** Feedback imediato para decisões de planejamento.

**RNF01.3 - Renderização de Interface**  
Alternância entre abas ≤ 100ms.  
**Justificativa:** Experiência fluida e profissional.

---

## 📱 RNF02 - USABILIDADE

**RNF02.1 - Responsividade**  
Interface deve adaptar-se a diferentes telas (desktop, tablet, mobile).

**RNF02.2 - Intuitividade**  
Usuário deve conseguir adicionar a primeira matéria em ≤ 3 cliques.

**RNF02.3 - Feedback Visual**  
Todas as ações devem ter confirmação visual imediata.

---

## 🔧 RNF03 - COMPATIBILIDADE

**RNF03.1 - Navegadores**  
Compatível com Chrome ≥90, Firefox ≥88, Edge ≥90, Safari ≥14.

**RNF03.2 - Offline**  
Sistema deve funcionar 100% offline após carregamento inicial.

---

## ♿ RNF04 - ACESSIBILIDADE

**RNF04.1 - Navegação por Teclado**  
Todas as funções acessíveis via Tab, Enter e Esc.

**RNF04.2 - Contraste Visual**  
Interface com contraste mínimo de 4.5:1 para legibilidade.
