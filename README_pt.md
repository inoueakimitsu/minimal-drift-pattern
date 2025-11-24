# Padrão de Desvio Mínimo (Minimal Drift Pattern)

- [Versão em Inglês (README.md)](./README.md)
- [Versão em Japonês (README_ja.md)](./README_ja.md)
- [Versão em Chinês (README_zh.md)](./README_zh.md)
- [Versão em Espanhol (README_es.md)](./README_es.md)
- [Versão em Russo (README_ru.md)](./README_ru.md)
- [Versão em Francês (README_fr.md)](./README_fr.md)
- [Versão em Hindi (README_hi.md)](./README_hi.md)
- [Versão em Árabe (README_ar.md)](./README_ar.md)

## Conclusão (Pontos Principais Primeiro)

![figure1](./figure1.drawio.png)

**Padrão de Desvio Mínimo** é um método de uso geral para refletir novas mudanças como "diffs" mínimos, mantendo o relacionamento entre uma origem (S) e um destino (D).
Ele enfatiza uma abordagem "inercial" à edição, onde a intenção e estrutura originais (por exemplo, traduções, comentários ou imagens) são preservadas tanto quanto possível durante as atualizações.

Embora possa ser altamente útil com fluxos de trabalho baseados em IA, como Modelos de Linguagem de Grande Escala (LLMs) ou Modelos de Visão-Linguagem (VLMs), também se aplica a qualquer processo de edição com intervenção humana.
Neste documento, ilustraremos como funciona com o exemplo mais direto: traduzir comentários em inglês e japonês no código.

---

## 1. Introdução

No desenvolvimento de software e manutenção de documentação, **"informação de origem (S) e sua informação correspondente (D)"** podem inicialmente ser consistentes, mas podem ficar dessincronizadas se um lado for atualizado enquanto o outro não.
Este problema se torna ainda mais notável quando automação (por exemplo, tradução automática ou geração baseada em LLM) está envolvida — cada vez que você atualiza um lado, o outro pode começar a desviar, levando a inconsistências repetidas.

**Padrão de Desvio Mínimo** define explicitamente a consistência entre S e D. Quando você faz mudanças, você visa manter o "Diff" (diferença) ao mínimo, reduzindo assim o risco dos dois lados se desviarem um do outro ao longo de múltiplas atualizações.

---

## 2. Definição do Problema

### 2.1 Origem (S) e Destino (D)

- **S**: Um elemento de um certo domínio (por exemplo, comentários originais em inglês)
- **D**: Um elemento de outro domínio (por exemplo, comentários em japonês)

Quando estes dois têm um relacionamento correspondente, denotamos usando a seguinte função:

$$
Consistent(s, d) =
\begin{cases}
1 & \text{(se s e d estão em um relacionamento correspondente válido)} \\
0 & \text{(se não estão)}
\end{cases}
$$

### 2.2 Consistente e Diff

- **Consistent(s, d)**: Uma função binária indicando se uma origem $s$ e um destino $d$ estão em correspondência correta.
- **Diff(s', s'')**: Uma função de valor real medindo o grau de diferença entre dois elementos de origem $s'$ e $s''$. Um valor maior significa uma diferença maior.

Essas funções **não estão limitadas a LLMs ou VLMs**. Você poderia simplesmente usar uma métrica de distância de strings para texto, ou diferenças no nível de pixel para imagens — o que fizer sentido no seu projeto.

---

## 3. Visão Geral do Padrão de Desvio Mínimo

### 3.1 Motivação

- Mesmo que você alinhe origem e destino uma vez, ao longo do tempo um lado pode mudar, causando inconsistências.
- Regenerar completamente o destino com tradução automática ou alguma abordagem automatizada pode levar a mudanças radicais, tornando mais difícil manter ou rastrear diferenças ao longo do tempo.
- **Padrão de Desvio Mínimo** propõe fluxos de trabalho de edição que mantêm as atualizações mínimas, garantindo que você mantenha ou restaure rapidamente relacionamentos `Consistent`.

### 3.2 Fluxo de Trabalho Típico

1. **Verificar a Correspondência Existente**
   Assuma $Consistent(s_0, d_0) = 1$ para uma origem $s_0$ e um destino $d_0$.
2. **O Destino é Modificado**
   Por exemplo, o usuário muda $d_0$ para $d_1$.
3. **Atualizar a Origem**
   Você precisa encontrar uma origem $s$ tal que `Consistent(s, d_1) = 1`. Entre todas as escolhas possíveis, você escolhe o $s$ que minimiza `Diff(s, s_0)` para manter o desvio o menor possível.
4. **Realizar a Edição**
   Se estiver usando um LLM, você pode instruí-lo com "incorpore apenas as mudanças mínimas necessárias."
   Se estiver fazendo isso manualmente, você se concentra em copiar apenas as mudanças exatas feitas no outro lado.

---

## 4. Casos de Uso

Embora nos concentremos em **traduzir comentários de código** como exemplo principal, você pode aplicar este padrão a muitos outros cenários.
Também encorajamos você a propor **novos casos de uso via Issues** se descobrir cenários adicionais onde este método pode ser benéfico.

### 4.1 Traduzindo Comentários de Código (Caso de Uso 1)

- **S:** Comentários em inglês em um programa
- **D:** Comentários em japonês em um programa
- **Consistent:** Se os comentários em inglês e japonês correspondem adequadamente
- **Diff:** Quantidade de mudança nos comentários em inglês (por exemplo, redação, estrutura, etc.)

#### 4.1.1 Exemplo Específico

- **Japonês (d_0):**
  > TODO: ユーザー ID の生成方法を UUID などを使用して安全な実装に変更します。

- **Inglês (s_0):**
  > TODO: Change the user ID generation method to a secure implementation using UUID or similar.

Agora imagine que modificamos o texto japonês (d_0) para o seguinte, adicionando "v4":

- **Japonês (d_1):**
  > TODO: ユーザー ID の生成方法を UUID **v4** などを使用して安全な実装に変更します。

Uma tradução automática ingênua pode alterar significativamente a estrutura da frase em inglês. No entanto, **Desvio Mínimo** nos encoraja a manter a frase original em inglês e apenas adicionar a parte "v4".

#### 4.1.2 Exemplo de Implementação (Prompt de Tradução)

Abaixo está um prompt de exemplo para um LLM que o instrui a produzir uma tradução com o diff mínimo:

> **Prompt (exemplo):**
> ```
> Você recebe os seguintes textos.
> A partir daqui, traduza a frase japonesa 1 apropriadamente para criar a frase inglesa 1.
>
> - Frase japonesa 0
> - Frase inglesa 0 (Esta é uma tradução da Frase japonesa 0)
> - Frase japonesa 1 (uma reescrita parcial da Frase japonesa 0)
>
> Você deve seguir os passos abaixo para completar a tradução.
>
> Passos:
> - Primeiro, examine de forma abrangente as mudanças feitas da Frase japonesa 0 para a Frase japonesa 1.
> - Em seguida, traduza todas essas mudanças para a frase inglesa.
> - Relate a tradução resultante como Frase inglesa 1.
>
> Siga estas regras:
> - Minimize as mudanças da Frase 0 para a Frase 1. Não faça mudanças na estrutura da frase a menos que necessário.
> - Certifique-se de que a mudança na frase japonesa e a mudança na frase inglesa sejam idênticas sem omissões. Ou seja, afirme (frase inglesa 1 - frase inglesa 0) == (frase japonesa 1 - frase japonesa 0).
> ```

Este prompt diz claramente ao LLM para **aplicar apenas as diferenças essenciais** na tradução em inglês, preservando a estrutura da frase original tanto quanto possível enquanto adiciona a nova parte "v4".

---

### 4.2 Geração Automática de Código (Caso de Uso 2)

- **S:** Código-fonte
- **D:** Comentários (em japonês ou inglês)
- **Consistent:** Se o código e os comentários correspondem
- **Diff:** O quanto o código em si mudou

Se uma ferramenta de geração reescreve drasticamente o código, você pode perder o alinhamento com os comentários existentes. Aplicar este padrão ajuda a minimizar a discrepância entre código e documentação.

### 4.3 Geração Automática de Imagens (Caso de Uso 3)

- **S:** Uma imagem gerada
- **D:** O prompt usado para gerar essa imagem
- **Consistent:** Se a imagem e o prompt correspondem
- **Diff:** A diferença nas imagens (no nível de pixel ou conceitual)

Ao modificar iterativamente os prompts de forma mínima, você pode reter muito do estilo ou conteúdo da imagem anterior enquanto faz pequenos ajustes.

### 4.4 Outras Aplicações

Padrão de Desvio Mínimo se aplica a **qualquer cenário onde você mantém dois itens correspondentes (S e D) e deseja apenas edições parciais**.
Sinta-se à vontade para abrir uma **Issue** se tiver ideias adicionais!

---

## 5. Visão Geral Visual

Aqui está um diagrama Mermaid simples ilustrando como origens, destinos e Consistent interagem:

```mermaid
flowchart LR
    A[(s0 em S)] -- "Consistent(s0,d0)=1" --> B[(d0 em D)]
    B -- "mudou → d1" --> B2[(d1 em D)]
    A -- "queremos → s1" --> A2[(s1 em S)]
    A2 -- "Consistent(s1,d1)=1 & Diff(s1,s0) minimizado" --> B2
```

1. Inicialmente, $s_0$ e $d_0$ são consistentes (`Consistent = 1`).
2. Uma vez que $d_0$ muda para $d_1$, procuramos $s_1$ tal que `Consistent(s1, d1) = 1`.
3. Editamos $s_0$ em $s_1$ de modo que $\mathrm{Diff}(s_1, s_0)$ permaneça o menor possível.

---

## 6. Dicas de Implementação

1. **Definindo a Função Diff**
   - Para texto, considere usar distância de edição ou uma métrica de similaridade semântica.
   - Para imagens, você pode usar diferenças pixel a pixel ou características de nível superior.

2. **Critérios para Consistência**
   - Para traduções, você pode confiar em uma verificação de tradução automática mais revisão humana.
   - Para código versus comentários, você pode confiar em testes ou outras etapas de validação.
   - Os detalhes dependem das necessidades do seu projeto.

3. **Fluxo de Trabalho de Edição**
   - Com um LLM, instrua-o explicitamente: "Incorpore apenas as mudanças que você detectar; preserve a estrutura anterior."
   - Com edição manual, aplique o mesmo princípio: incorpore apenas os diffs exatos do outro lado.

---

## 7. Sobre

- **Nome do Padrão:** Padrão de Desvio Mínimo (Minimal Drift Pattern)
- **Repositório:** [minimal-drift-pattern](https://github.com/inoueakimitsu/minimal-drift-pattern)
- **Autor:** Akimitsu Inoue
