# BOOKMARKLETS EPROC

Dois bookmarklets em JavaScript puro para o **Eproc**: um salva os localizadores do processo em um lembrete antes da remessa a outra unidade (por exemplo, o CEJUSC); o outro os restaura quando o processo retorna.

![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-puro-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-nenhuma-brightgreen?style=flat-square)
![Testado no Chrome](https://img.shields.io/badge/testado%20no-Chrome-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Como funciona](#como-funciona)
- [Instalação (Chrome)](#instalação-chrome)
- [Como usar](#como-usar)
- [Limitações e solução de problemas](#limitações-e-solução-de-problemas)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Licença](#licença)

---

## Sobre o projeto

Quando um processo é remetido a outra unidade (como o CEJUSC), os localizadores que organizavam o trabalho da unidade de origem se perdem até o retorno. Recadastrá-los manualmente toma tempo e está sujeito a esquecimentos.

Este projeto resolve isso com dois bookmarklets:

| Favorito              | O que faz                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| **↗️- Save Loc**      | Copia os localizadores atuais do processo para um **lembrete** identificado pelo marcador `eCaTbn459`. |
| **↙️- Restaura Locs** | Lê esse lembrete e **recadastra** os localizadores no processo.                                        |

> Os nomes dos favoritos não são mandatórios. O usuário poderá escolher qualquer um.

> [!IMPORTANT]
> Projeto **independente**, sem vínculo oficial com o Tribunal de Justiça do Estado do Paraná (TJPR) nem com os mantenedores do Eproc. Use por sua conta e risco.

---

## Como funciona

1. **Antes da remessa:** o **↗️- Save Loc** cria no processo um lembrete cujo texto começa com `eCaTbn459:`, seguido dos nomes dos localizadores atuais.
2. **No retorno:** o **↙️- Restaura Locs** encontra esse lembrete, lê os códigos e pede ao Eproc que inclua os localizadores no processo.

O marcador `eCaTbn459` é apenas uma sequência aleatória que identifica o lembrete criado pela ferramenta.

### Exemplo do início ao fim (dados fictícios)

> Processo **0000000-00.0000.0.00.0000** _(exemplo)_ com os localizadores **"EXEMPLO - Aguardando audiência"** e **"EXEMPLO - Prioridade"** _(exemplos)_.

1. Na página do processo, você clica em **↗️- Save Loc**.
2. A página recarrega e aparece um lembrete com o texto:
   `eCaTbn459: EXEMPLO - Aguardando audiência, EXEMPLO - Prioridade`
3. Você remete o processo ao CEJUSC normalmente.
4. O processo retorna. Na página do processo, você clica em **↙️- Restaura Locs**.
5. A página recarrega e os localizadores **"EXEMPLO - Aguardando audiência"** e **"EXEMPLO - Prioridade"** voltam a constar no processo.
6. Você confere os localizadores e **exclui manualmente** o lembrete `eCaTbn459` (veja [Como usar](#como-usar)).

---

## Instalação (Chrome)

Você vai criar **dois favoritos** no Google Chrome. Em cada um, o código vai no campo **URL**.

1. Mostre a barra de favoritos: **Ctrl + Shift + B**.
2. Clique com o botão direito na barra de favoritos e escolha **Adicionar página…**
   _(ou abra o Gerenciador de favoritos com **Ctrl + Shift + O**, clique em **⋮** e escolha **Adicionar novo favorito**)_.
3. Preencha o **Nome** e a **URL** conforme abaixo e clique em **Salvar**.
4. Repita para o segundo favorito.

> [!WARNING]
>
> - Cole o código no campo **URL do favorito**, e **não** na barra de endereço do navegador.
> - Copie o bloco **inteiro**, começando em `javascript:`. Use o botão de copiar do GitHub (canto superior direito do bloco).
> - Os caracteres codificados, como `%3D` e `%7B`, são **intencionais**. Não altere, não apague e não quebre a linha.

### Favorito 1 — salvar localizadores

**Nome:**

```text
↗️- Save Loc
```

**URL:**

```text
javascript:(()%3D>%7Bvar S%3D(a%2Cr)%3D>()%3D>%7Btry%7Breturn r%7C%7Ca((r%3D%7Bexports%3A%7B%7D%7D).exports%2Cr)%2Cr.exports%7Dcatch(n)%7Bthrow r%3D0%2Cn%7D%7D%3Bvar %24%3DS(()%3D>%7Bvar u%2Cm%3Btry%7Blet a%3D"eCaTbn459"%2Cr%3D%7BfldLembretes%3A%7Bselector%3A"%23fldLembretes"%7D%2Clistdivslembretes%3A%7Bselector%3A"div.desLembrete"%2Cparent%3A"fldLembretes"%2Call%3A!0%2Coptional%3A!0%7D%2Cdivlembretes%3A%7Bselector%3A"%23divConteudoLembretes"%2Coptional%3A!0%7D%7D%3Bfor(let e of Object.values(r))%7Blet o%3De.parent%3Fr%5Be.parent%5D.el%3Adocument%3Bif(!o)%7Be.el%3Dnull%3Bcontinue%7De.el%3De.all%3Fo.querySelectorAll(e.selector)%3Ao.querySelector(e.selector)%7Dlet n%3DObject.entries(r).filter((%5B%2Ce%5D)%3D>%7Bvar o%3Breturn!e.optional%26%26!(e.all%3F(o%3De.el)!%3Dnull%26%26o.length%3Ae.el)%7D).map((%5Be%2Co%5D)%3D>%60%24%7Be%7D (%24%7Bo.selector%7D)%60)%3Bif(n.length>0)%7Balert(%60Elementos n%5CxE3o encontrados%3A%0A%24%7Bn.join(%60%0A%60)%7D%60)%3Breturn%7Dlet p%3D(e%2Co)%3D>%7Bfor(let t%3De%3Bt%26%26t!%3D%3Do%3Bt%3Dt.parentElement)if(t.style.display%3D%3D%3D"none")return!0%3Breturn!1%7D%2Ci%3D((e%2Co%2Ct)%3D>%7Blet x%3D%60%24%7Be%7D%3A%60%2Cs%3Dnull%3Bfor(let c of o!%3Dnull%3Fo%3A%5B%5D)if(c.textContent.trimStart().startsWith(x))%7Bif(!p(c%2Ct))return%7Bel%3Ac%2Cexcluido%3A!1%7D%3Bs!%3Dnull%7C%7C(s%3Dc)%7Dreturn s%3F%7Bel%3As%2Cexcluido%3A!0%7D%3Anull%7D)(a%2Cr.listdivslembretes.el%2Cr.fldLembretes.el)%3Bif(i)%7Balert(i.excluido%3F"O lembrete foi exclu%5CxEDdo%2C mas a p%5CxE1gina est%5CxE1 desatualizada. Atualize com F5."%3A"O lembrete j%5CxE1 existe.")%3Breturn%7Dlet h%3De%3D>%5B...e%5D.map(o%3D>%7Bif(%2F%5BA-Za-z0-9%5C-_.\~%5D%2F.test(o))return o%3Blet t%3Do.codePointAt(0)%3Breturn t<%3D255%3F"%25"%2Bt.toString(16).toUpperCase().padStart(2%2C"0")%3AencodeURIComponent(%60%26%23%24%7Bt%7D%3B%60)%7D).join("")%2Cg%3DJSON.parse(document.querySelector("input%23hdnSelLocalizadoresProcesso").value.trim().replace(%2F%5Cs%7B1%2C%7D%2Fg%2C" ").replace(%2F'%2Fg%2C'"'))%2Cb%3Dh(%60%24%7Ba%7D%3A %24%7Bg.map(e%3D>%60%24%7Be.text%7D<div hidden>%24%7Be.id%7D<%2Fdiv>%60).join("%2C ")%7D%60)%2Cl%3Dnew URLSearchParams(window.location.search)%2Cd%3Dwindow.location.origin%2Cf%3D(m%3D(u%3D%5B...document.scripts%5D.map(e%3D>e.textContent).join(%60%0A%60).match(%2F(controlador_ajax%5C.php%5C%3Facao_ajax%3Dmontar_localizadores%5B%5E"'%5D*)%5B"'%5D%2F))%3D%3Dnull%3Fvoid 0%3Au%5B1%5D)!%3Dnull%3Fm%3Anull%2C_%3Dnew URLSearchParams(f).get("idOrgao")%3Bfetch(%60%24%7Bd%7D%2Feproc%2Fcontrolador.php%3Facao%3Dprocesso_lembrete_destino_cadastrar%26acao_origem%3Dprocesso_lembrete_destino_cadastrar%26txtNumProcesso%3D%24%7Bl.get("num_processo")%7D%26pagina%3Dprocesso_selecionar%26processos%3D%26sin_abrir_link_janela%3DS%26hdnMostrarSoRelevantes%3Dfalse%26hash%3D%24%7Bl.get("hash")%7D%60%2C%7Bheaders%3A%7Baccept%3A"text%2Fhtml%2Capplication%2Fxhtml%2Bxml%2Capplication%2Fxml%3Bq%3D0.9%2Cimage%2Fjxl%2Cimage%2Favif%2Cimage%2Fwebp%2Cimage%2Fapng%2C*%2F*%3Bq%3D0.8%2Capplication%2Fsigned-exchange%3Bv%3Db3%3Bq%3D0.7"%2C"accept-language"%3A"pt-BR%2Cpt%3Bq%3D0.9%2Cen-US%3Bq%3D0.8%2Cen%3Bq%3D0.7"%2C"cache-control"%3A"max-age%3D0"%2C"content-type"%3A"application%2Fx-www-form-urlencoded"%2Cpriority%3A"u%3D0%2C i"%2C"upgrade-insecure-requests"%3A"1"%7D%2Creferrer%3A%60%24%7Bd%7D%2Feproc%2Fcontrolador.php%3Facao%3Dprocesso_lembrete_destino_cadastrar%26txtNumProcesso%3D%24%7Bl.get("num_processo")%7D%26sin_abrir_link_janela%3DS%26pagina%3Dprocesso_selecionar%26hash%3D%24%7Bl.get("hash")%7D%60%2Cbody%3A%60mostrarDesativados%3DS%26hdnInfraTipoPagina%3D2%26txaDescricao%3D%24%7Bb%7D%26hdnCaracteres%3D2995%26sin_abrir_link_janela%3DS%26bolSubformLembrete%3D%26rdInternoExterno%3Dinterno%26selOrgaoDestino%3D%24%7B_%7D%26selUsuariosDestino%3Dnull%26selUsuariosDestinoSelecionados%3Dnull%26txtUsuario%3D%26hdnIdUsuario%3D%26hdnUsuarios%3D%26selExternoProcuradoresProcesso%3D%26selExternoProcuradoresProcessoSelecionados%3D%26txtDataInicio%3D%26txtDataTermino%3D%26idProcessoLembreteDestino%3D%26numSeqProcesso%3D%26idProcesso%3D%26selCorLembrete%3D000000000000000000000000000001%26sbmSalvar%3DSalvar%26hdnUsuariosExternoProcuradoresProcesso%3D%60%2Cmethod%3A"POST"%2Cmode%3A"cors"%2Ccredentials%3A"include"%7D).then(()%3D>%7BsetTimeout(()%3D>location.reload()%2C1e3)%7D)%7Dcatch(a)%7Bconsole.error(a)%2Calert(%60Erro%3A %24%7Ba.message%7D%60)%7D%7D)%3B%24()%3B%7D)()%3B%0A
```

### Favorito 2 — restaurar localizadores

**Nome:**

```text
↙️- Restaura Locs
```

**URL:**

```text
javascript:(()%3D>%7Bvar S%3D(c%2Co)%3D>()%3D>%7Btry%7Breturn o%7C%7Cc((o%3D%7Bexports%3A%7B%7D%7D).exports%2Co)%2Co.exports%7Dcatch(i)%7Bthrow o%3D0%2Ci%7D%7D%3Bvar z%3DS(()%3D>%7B(async()%3D>%7Bvar c%2Co%2Ci%2Cm%2Cp%2Ch%3Btry%7Blet d%3D"eCaTbn459"%2Cn%3D%7BfldLembretes%3A%7Bselector%3A"%23fldLembretes"%7D%2Clistdivslembretes%3A%7Bselector%3A"div.desLembrete"%2Cparent%3A"fldLembretes"%2Call%3A!0%7D%7D%3Bfor(let e of Object.values(n))%7Blet t%3De.parent%3Fn%5Be.parent%5D.el%3Adocument%3Bif(!t)%7Be.el%3Dnull%3Bcontinue%7De.el%3De.all%3Ft.querySelectorAll(e.selector)%3At.querySelector(e.selector)%7Dlet f%3DObject.entries(n).filter((%5B%2Ce%5D)%3D>%7Bvar t%3Breturn!e.optional%26%26!(e.all%3F(t%3De.el)!%3Dnull%26%26t.length%3Ae.el)%7D).map((%5Be%2Ct%5D)%3D>%60%24%7Be%7D (%24%7Bt.selector%7D)%60)%3Bif(f.length>0)%7Balert(%60Elementos n%5CxE3o encontrados%3A%0A%24%7Bf.join(%60%0A%60)%7D%60)%3Breturn%7Dlet L%3D(e%2Ct)%3D>%7Bfor(let r%3De%3Br%26%26r!%3D%3Dt%3Br%3Dr.parentElement)if(r.style.display%3D%3D%3D"none")return!0%3Breturn!1%7D%2C_%3D((e%2Ct%2Cr)%3D>%7Blet s%3D%60%24%7Be%7D%3A%60%2Ca%3Dnull%3Bfor(let l of t!%3Dnull%3Ft%3A%5B%5D)%7Bif(!l.textContent.trimStart().startsWith(s))continue%3Blet j%3Dl.parentElement.id.replace(%2F%5CD%2Fg%2C"").trim()%3Bif(!L(l%2Cr))return%7Bel%3Al%2Cexcluido%3A!1%2CidLembrete%3Aj%7D%3Ba!%3Dnull%7C%7C(a%3D%7Bel%3Al%2CidLembrete%3Aj%7D)%7Dreturn a%3F%7Bel%3Aa.el%2Cexcluido%3A!0%2CidLembrete%3Aa.idLembrete%7D%3Anull%7D)(d%2Cn.listdivslembretes.el%2Cn.fldLembretes.el)%3Bif(!_)%7Balert("Lembrete n%5CxE3o encontrado.")%3Breturn%7Dlet w%3D%5B..._.el.textContent.matchAll(%2F%23%23(.%2B%3F)%23%23%2Fg)%5D.map(e%3D>e%5B1%5D.trim()).filter(Boolean)%3Bconsole.log(w)%3Blet x%3Dnew URLSearchParams(window.location.search)%2Cb%3Dwindow.location.origin%2CE%3D(o%3D(c%3D%5B...document.scripts%5D.map(e%3D>e.textContent).join(%60%0A%60).match(%2Furl%5Cs*%3A%5Cs*%5B"'%5D(controlador_ajax%5C.php%5C%3Facao_ajax%3Dmontar_localizadores%5B%5E"'%5D*)%5B"'%5D%2F))%3D%3Dnull%3Fvoid 0%3Ac%5B1%5D)!%3Dnull%3Fo%3Anull%2CP%3D(m%3D(i%3D%5B...document.scripts%5D.map(e%3D>e.textContent).join(%60%0A%60).match(%2F(controlador_ajax%5C.php%5C%3Facao_ajax%3Ddesativar_lembrete%5B%5E"'%5D*)%5B"'%5D%2F))%3D%3Dnull%3Fvoid 0%3Ai%5B1%5D)!%3Dnull%3Fm%3Anull%2C%24%3D(h%3D(p%3D%5B...document.scripts%5D.map(e%3D>e.textContent).join(%60%0A%60).match(%2Furl%5Cs*%3A%5Cs*%5B"'%5D(controlador_ajax%5C.php%5C%3Facao_ajax%3Dalterar_localizadores%5B%5E"'%5D*)%5B"'%5D%2F))%3D%3Dnull%3Fvoid 0%3Ap%5B1%5D)!%3Dnull%3Fh%3Anull%3Bclass q extends Error%7Bconstructor(t)%7Bsuper(%60HTTP %24%7Bt.status%7D %24%7Bt.statusText%7D%60)%2Cthis.name%3D"ErroHttp"%2Cthis.status%3Dt.status%7D%7Dlet T%3Dasync(e%2C%7Btimeout%3At%3D1e4%2C...r%7D%3D%7B%7D)%3D>%7Blet s%3Dawait fetch(e%2C%7Bcredentials%3A"include"%2Csignal%3AAbortSignal.timeout(t)%2C...r%7D)%3Bif(!s.ok)throw new q(s)%3Breturn s%7D%2Cg%3D%5B%5D%3Bfor(let e of document.querySelectorAll("%23fldLembretes div%5Bhidden%5D"))g.push(e.textContent.trim())%3Blet u%3Dnew URLSearchParams(%24)%2Cy%3Du.get("idProcesso")%2CA%3Du.get("idOrgao")%2Cv%3Du.get("hash")%2CR%3Dawait fetch(%60%24%7Bb%7D%2Feproc%2Fcontrolador_ajax.php%3Facao_ajax%3Dalterar_localizadores%26idProcesso%3D%24%7By%7D%26hash%3D%24%7Bv%7D%60%2C%7Bheaders%3A%7Baccept%3A"application%2Fjson%2C text%2Fjavascript%2C *%2F*%3B q%3D0.01"%2C"accept-language"%3A"pt-BR%2Cpt%3Bq%3D0.9%2Cen-US%3Bq%3D0.8%2Cen%3Bq%3D0.7"%2C"content-type"%3A"application%2Fx-www-form-urlencoded%3B charset%3DUTF-8"%2Cpriority%3A"u%3D0%2C i"%2C"x-requested-with"%3A"XMLHttpRequest"%7D%2Creferrer%3A%60%24%7Bb%7D%2Feproc%2Fcontrolador.php%3Facao%3Dprocesso_selecionar%26num_processo%3D%24%7Bx.get("num_processo")%7D%26hash%3D%24%7Bx.get("hash")%7D%60%2Cbody%3A%60strNovosLocalizadores%3D%24%7Bg.join("%2C")%7D%26strLocalizadoresDesativados%3D%60%2Cmethod%3A"POST"%2Cmode%3A"cors"%2Ccredentials%3A"include"%7D)%3BsetTimeout(()%3D>location.reload()%2C1e3)%7Dcatch(d)%7Bconsole.error(d)%2Calert(%60Erro%3A %24%7Bd.message%7D%60)%7D%7D)()%7D)%3Bz()%3B%7D)()%3B%0A
```

> [!TIP]
> O GitHub não permite links `javascript:` clicáveis, por isso não há botão de arrastar para a barra de favoritos. Uma página de instalação no GitHub Pages, com links arrastáveis, poderia facilitar esse passo: [PREENCHER: link da página de instalação, se for criada].

---

## Como usar

Os dois favoritos devem ser acionados **com a página do processo aberta** no Eproc (a tela de consulta do processo, onde aparecem as seções de lembretes e de localizadores).

### Etapa 1 — antes de remeter o processo: ↗️- Save Loc

1. Abra o processo no Eproc.
2. Confira se os localizadores atuais estão corretos.
3. Clique no favorito **↗️- Save Loc**.
4. Aguarde a página recarregar (cerca de 1 segundo após o envio).
5. Confira se apareceu o lembrete começando com `eCaTbn459:` e listando os localizadores.
6. Faça a remessa do processo ao destino normalmente.

### Etapa 2 — quando o processo retornar: ↙️- Restaura Locs

1. Abra o processo no Eproc.
2. Confirme que existe **apenas um** lembrete começando com `eCaTbn459:`.
3. Clique no favorito **↙️- Restaura Locs**.
4. Aguarde a página recarregar.
5. Confira, na seção **Localizador(es)**, se os localizadores foram incluídos.
6. **Exclua manualmente o lembrete `eCaTbn459`.** O bookmarklet não o apaga, e, enquanto ele existir, o **↗️- Save Loc** não criará um novo lembrete nesse processo.

### Mensagens que podem aparecer

| Mensagem                                                                     | Favorito          | O que significa                                                                                                                   | O que fazer                                                                                                 |
| ---------------------------------------------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `O lembrete já existe.`                                                      | ↗️- Save Loc      | Já há um lembrete `eCaTbn459` ativo no processo.                                                                                  | Confira se ele está atualizado. Se quiser salvar de novo, exclua-o, atualize a página (F5) e repita.        |
| `O lembrete foi excluído, mas a página está desatualizada. Atualize com F5.` | ↗️- Save Loc      | O lembrete foi excluído, mas a página ainda o exibe oculto.                                                                       | Pressione **F5** e clique de novo.                                                                          |
| `Lembrete não encontrado.`                                                   | ↙️- Restaura Locs | Não há lembrete que comece com `eCaTbn459:`.                                                                                      | Confira se a Etapa 1 foi feita neste processo.                                                              |
| `Elementos não encontrados: ...`                                             | Ambos             | A página não tem a estrutura esperada (seção de lembretes ausente ou, no caso do ↙️- Restaura Locs, nenhum lembrete no processo). | Verifique se está na página do processo. Se estiver, veja [Limitações](#limitações-e-solução-de-problemas). |
| `Erro: ...`                                                                  | Ambos             | Ocorreu uma falha durante a execução.                                                                                             | Anote a mensagem e veja [Solução de problemas](#o-que-fazer-se-algo-falhar).                                |

> [!NOTE]
> Se nada aparecer e a página recarregar, isso **não garante** que a operação deu certo: os bookmarklets não verificam a resposta do Eproc. **Sempre confira o resultado na tela.**

---

## VÍDEOS

---

## Limitações e solução de problemas

### Limitações

- **Depende da estrutura do Eproc.** Os bookmarklets podem deixar de funcionar se o layout do site mudar (renomeação de elementos da página) ou se as rotas das requisições forem alteradas.
- **Navegador:** testado somente no **Google Chrome** [PREENCHER: versão testada]. Outros navegadores não foram testados.
- **Tamanho do lembrete:** o lembrete tem limite de caracteres no Eproc (3000 caracteres). Processos com muitos localizadores podem não caber.
- **O lembrete não é apagado** automaticamente após a restauração.
- **Um processo por vez:** os favoritos agem apenas sobre o processo aberto na página.

### O que fazer se algo falhar

1. Atualize a página (**F5**) e tente de novo.
2. Confirme que você está logado e na página de consulta do processo.
3. Confira se o favorito foi colado inteiro, começando em `javascript:`, sem alterações.
4. Pressione **F12**, abra a aba **Console** e veja se há mensagens de erro em vermelho.

---

## Segurança e privacidade

- **O que é lido:** os localizadores do processo (campo oculto da página), os lembretes exibidos na página e parâmetros técnicos presentes no endereço e nos scripts da própria página.
- **Onde é gravado:** em um **lembrete interno** do próprio processo, no Eproc.
- **Para onde vão os dados:** as requisições são feitas apenas para o mesmo endereço do Eproc que está aberto no navegador (`window.location.origin`). O código **não envia dados para nenhum outro servidor**.
- **Age em seu nome:** os bookmarklets usam a **sua sessão** logada e **alteram dados do processo** (criam lembrete e incluem localizadores). Tudo fica registrado como ação do seu usuário.
- **Teste antes:** use primeiro em um processo sem importância e confira o resultado.
- **Processos sigilosos e LGPD:** o lembrete contém apenas os nomes e códigos dos localizadores, mas avalie se o seu uso é adequado em processos sob segredo de justiça e se está de acordo com as normas internas e com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018).

---

## Licença

Distribuído sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE).
