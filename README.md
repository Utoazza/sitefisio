# Cris Fisio Forense — Dra. Cristiane Bohm dos Santos

Site institucional e landing page de conversão da **Cris Fisio Forense Laudos & Perícias LTDA** (`CNPJ: 70.746.859/0001-20`), liderada pela **Dra. Cristiane Bohm dos Santos**, Fisioterapeuta Forense e Perita Judicial (`CREFITO-5 83.169/F` | **Membro Titular ABRAPEFI**), com mais de 20 anos de experiência clínica e pericial.

🌐 **Site no ar:** [crisfisioforense.com.br](https://crisfisioforense.com.br)

---

## Sobre o Projeto

Página desenvolvida em **HTML5, CSS3 e JavaScript puro**, hospedada no **GitHub Pages** com domínio próprio (`CNAME`) e DNS via Cloudflare, focada em:

- **Atendimento 100% online para todo o Brasil** em Consultoria Pericial Documental, com atuação formalizada via Pessoa Jurídica (`LTDA`) e emissão de Nota Fiscal.
- **Jornada direcionada (B2C vs. B2B):** Abas interativas separando o atendimento para **Pacientes/Segurados** (INSS e PCD) e **Advogados/Empresas** (parcerias PJ).
- **Alta conversão para WhatsApp:** Seletor clicável por condição/doença e formulário com máscara automática de telefone, validação de campos e envio direto formatado.
- **SEO técnico completo** para Google e Bing (`Schema.org` `ProfessionalService` com `legalName`/`taxID` + `FAQPage`, `sitemap.xml`, `robots.txt`, `canonical`, Open Graph e Twitter Cards).
- **Integração com tráfego pago e métricas:** Google Analytics 4 (`GA4`) com rastreamento de cliques em CTAs, seleção de abas, condições e formulário, além de estrutura pronta para **Meta Pixel**.
- **Identidade visual** em Roxo Nobre, Dourado e Off-White, 100% responsiva (mobile-first) com animações leves via `IntersectionObserver`.

---

## Áreas de Destaque no Site

- **INSS, Atestmed (10 dias) e Emenda Constitucional 143:** Reversão de negativas documentais, defesa no pente-fino permanente e produção prévia de prova técnica (CIF) para evitar suspensão judicial de até 60 dias.
- **Condições e Dores Crônicas:** Fibromialgia (Lei nº 15.176/2025), Hérnia de Disco, LER/DORT, Artrose/Artrite, Ombro/Manguito Rotador e sequelas de cirurgias ou acidentes.
- **Isenção PCD (IPVA 2027 e Carro 0km):** Laudo Cinesiológico-Funcional completo para fundamentação de isenção de IPI, ICMS e IPVA.
- **Para Advogados e Empresas (B2B / PJ):** Pareceres Cinesiológico-Funcionais (CIF), quesitos estratégicos, impugnação de laudos e pareceres de divergência com emissão de Nota Fiscal.

---

## Estrutura de Arquivos

```text
sitefisio/
├── CNAME                   # Configuração do domínio próprio (NÃO APAGAR)
├── index.html              # Estrutura semântica, abas B2C/B2B, FAQ, SEO e Schema.org (v4)
├── styles.css              # Identidade visual responsiva (Roxo Nobre + Dourado)
├── script.js               # Menu mobile, abas de perfil, FAQ, seletor WhatsApp, máscara e GA4/Pixel
├── manifest.json           # Configurações PWA e ícones
├── robots.txt              # Regras de indexação para buscadores
├── sitemap.xml             # Mapa do site para Google Search Console e Bing Webmaster Tools
├── logo_fisioterapia.png   # Logotipo e favicon
├── sua_foto.webp           # Foto principal otimizada (Hero e Open Graph)
├── foto_sobre.jpeg         # Foto da seção Sobre
└── README.md               # Documentação do repositório
```

---

## Manutenção e Boas Práticas

- **Cache de CSS/JS:** Ao alterar `styles.css` ou `script.js`, incremente o parâmetro de versão no `index.html` (ex.: `?v=4` para `?v=5`) e limpe o cache na Cloudflare (*Caching > Purge Everything*).
- **Ativação do Meta Pixel:** Basta descomentar o script do Meta Pixel no `<head>` do `index.html` e substituir `SEU_PIXEL_ID` pelo ID oficial da conta empresarial.
- **Segurança:** Como o repositório é público para uso do GitHub Pages, nunca suba documentos sensíveis (como Contrato Social, Cartão CNPJ em PDF ou chaves de API) nesta pasta.
