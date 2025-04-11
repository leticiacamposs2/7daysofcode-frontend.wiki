## 📝 Tabela de Acompanhamento
| **Data**       | **Responsável**  | **Número da GMUD** | **Descrição Resumida**        | **Status**        | **Rollback (Sim/Não)** | **Link do PR**                               | **Observações**          |
|-----------------|------------------|---------------------|--------------------------------|-------------------|------------------------|---------------------------------------------|--------------------------|
| 12/02/2025     | Leticia Campos   | GMUD-1234           | Correção de bug no login       | Sucesso           | Não                    | [PR-1234](https://github.com/link-do-pr)    | Melhorou o acesso.       |
| 18/02/2025     | Pedro Souza      | GMUD-1235           | Atualização do módulo X        | Falha             | Sim                    | [PR-1235](https://github.com/link-do-pr)    | Erro ao carregar dados.  |
| 22/02/2025     | Ana Martins      | GMUD-1236           | Nova funcionalidade de alerta  | Sucesso           | Não                    | [PR-1236](https://github.com/link-do-pr)    | Funcionalidade aceita.   |

---

## 🔍 Postmortem - Fevereiro 2025

### Objetivo
Registrar aprendizados e melhorar a gestão de futuras implantações.

### 📌 Lista de Postmortems
| **Data**       | **Implantação**   | **Motivo do Problema**     | **Impacto**                | **Ações Corretivas**         |
|-----------------|-------------------|----------------------------|----------------------------|------------------------------|
| 18/02/2025     | GMUD-1235         | Atualização incompatível   | Módulo X ficou inoperante  | Implementar testes automatizados antes de PRs críticos. |

---

## 💬 WR (Workshop de Retrospectiva) - Fevereiro 2025

### Resumo do WR
- **Data do WR**: 31/02/2025
- **Participantes**: Leticia Campos, Pedro Souza, Ana Martins, equipe técnica.
- **Formato**: Discussão guiada com post-its virtuais.

### Pontos Abordados
1. **O que foi bem**:
   - Planejamento detalhado das mudanças críticas.
   - Documentação atualizada ajudou na execução.

2. **O que pode melhorar**:
   - Testar mais cenários de integração antes da aprovação de PRs.
   - Melhor comunicação entre times durante o processo de rollback.

3. **Ações Decididas**:
   - Adicionar mais verificações nos pipelines CI/CD.
   - Realizar simulações de rollback trimestrais.

---

[⬅️ Voltar para a Página Inicial](./Home)
