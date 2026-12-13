---
layout: project
title: In-House Tools
description: "Supplier intake, e-commerce search, visuals, personalisation: four internal tools I designed and built for a small team."
role: Design & development (with AI as a production tool)
role_short: Design & development
context: Multi-brand e-commerce SME, Strasbourg
year: 2024-2026
project_type: Internal tools
home_order: 1
wink: progress
last_modified_at: 2026-12-13
categories: tools ux-ui
cover_image: /assets/img/tools/social-generator-brand-a-ui.webp

# --- Layout C "Gallery with captions" (see _projects/spin_app.md) ---
# ANONYMISED on purpose: never write the employer's name, its brands or internal data
# here, nor show them in a capture. Figures given by Ale (2026-12-13): do not change them.
case_layout: c
summary: In a small team, every repetitive task costs hours. I spot those tasks, design the tool, build it and train the team to use it.
hero_image: /assets/img/tools/social-generator-brand-a-ui.webp
hero_w: 1680
hero_h: 1150
hero_bg: "#F2F1F0"
hero_art_max: 1200
hero_alt: "The visual generator in Brand A mode: template and text settings on the left, the finished visual in the middle, the caption on the right"
fr:
  description: "Réception fournisseurs, recherche e-commerce, visuels, personnalisation : quatre outils internes que j'ai conçus et construits pour une petite équipe."
  role: "Conception & développement (avec l'IA comme outil de production)"
  role_short: Conception & développement
  context: PME e-commerce multi-marques, Strasbourg
  project_type: Outils internes
  summary: "Dans une petite équipe, chaque tâche répétitive coûte des heures. J'identifie ces tâches, je conçois l'outil, je le construis et je forme l'équipe à l'utiliser."
  hero_alt: "Le générateur de visuels en mode Brand A : les réglages du gabarit et des textes à gauche, le visuel fini au centre, la légende à droite"
---
<p class="only-fr" lang="fr">Voilà ce que j'ai construit, et pourquoi. Vous ne verrez ni le nom de l'entreprise ni ses marques&nbsp;: ce sont des outils internes, je les montre anonymisés.</p>
<p class="only-en" lang="en">Here is what I built, and why. You won't see the company's name or its brands: these are internal tools, so I show them anonymised.</p>

<h2><span class="only-fr" lang="fr">Réception fournisseurs par import</span><span class="only-en" lang="en">Supplier intake by file import</span></h2>

<dl class="tool-steps">
<div><dt><span class="only-fr" lang="fr">Problème</span><span class="only-en" lang="en">Problem</span></dt><dd><span class="only-fr" lang="fr">La saisie des livraisons prenait 1 à 2&nbsp;h, et plusieurs jours en haute saison.</span><span class="only-en" lang="en">Entering deliveries took 1 to 2&nbsp;hours, and several days at peak season.</span></dd></div>
<div><dt><span class="only-fr" lang="fr">Ce que j'ai fait</span><span class="only-en" lang="en">What I did</span></dt><dd><span class="only-fr" lang="fr">J'ai construit un import de fichiers fournisseurs. Il contrôle les anomalies, et une personne valide.</span><span class="only-en" lang="en">I built an import for supplier files. It checks for anomalies, and a person validates.</span></dd></div>
<div class="is-result"><dt><span class="only-fr" lang="fr">Résultat</span><span class="only-en" lang="en">Result</span></dt><dd><span class="only-fr" lang="fr">Environ 10&nbsp;minutes par réception.</span><span class="only-en" lang="en">About 10&nbsp;minutes per intake.</span></dd></div>
</dl>

{%- comment -%} <!-- TODO Ale: capture anonymisée -->
Put the image in assets/img/tools/, set w and h, then move this line out of the comment:
{% raw %}{% include case/figure.html src="/assets/img/tools/in-house-intake.webp" w=0 h=0 alt="The supplier file import screen, with the list of anomalies to validate" alt_fr="L'écran d'import des fichiers fournisseurs, avec la liste des anomalies à valider" %}{% endraw %}
{%- endcomment -%}

<h2><span class="only-fr" lang="fr">Moteur de recherche e-commerce</span><span class="only-en" lang="en">E-commerce search engine</span></h2>

<dl class="tool-steps">
<div><dt><span class="only-fr" lang="fr">Problème</span><span class="only-en" lang="en">Problem</span></dt><dd><span class="only-fr" lang="fr">La recherche du site passait par un abonnement SaaS à ~50&nbsp;€/mois.</span><span class="only-en" lang="en">The shop's search relied on a SaaS subscription at ~€50/month.</span></dd></div>
<div><dt><span class="only-fr" lang="fr">Ce que j'ai fait</span><span class="only-en" lang="en">What I did</span></dt><dd><span class="only-fr" lang="fr">J'ai construit un module de recherche PrestaShop sur mesure. Il est aujourd'hui en production.</span><span class="only-en" lang="en">I built a custom PrestaShop search module. It is in production today.</span></dd></div>
<div class="is-result"><dt><span class="only-fr" lang="fr">Résultat</span><span class="only-en" lang="en">Result</span></dt><dd><span class="only-fr" lang="fr">Abonnement résilié, ~600&nbsp;€/an économisés.</span><span class="only-en" lang="en">Subscription cancelled, ~€600/year saved.</span></dd></div>
</dl>

{%- comment -%} <!-- TODO Ale: capture anonymisée -->
Put the image in assets/img/tools/, set w and h, then move this line out of the comment:
{% raw %}{% include case/figure.html src="/assets/img/tools/in-house-search.webp" w=0 h=0 alt="The results of the search engine on the online shop" alt_fr="Les résultats du moteur de recherche sur la boutique en ligne" %}{% endraw %}
{%- endcomment -%}

<h2><span class="only-fr" lang="fr">Générateur de visuels</span><span class="only-en" lang="en">Visual generator</span></h2>

<dl class="tool-steps">
<div><dt><span class="only-fr" lang="fr">Problème</span><span class="only-en" lang="en">Problem</span></dt><dd><span class="only-fr" lang="fr">Un visuel de marque demandait 30 à 45&nbsp;min.</span><span class="only-en" lang="en">A brand visual took 30 to 45&nbsp;min.</span></dd></div>
<div><dt><span class="only-fr" lang="fr">Ce que j'ai fait</span><span class="only-en" lang="en">What I did</span></dt><dd><span class="only-fr" lang="fr">J'ai construit un outil qui intègre déjà la charte (couleurs, typographie). Vous choisissez un gabarit, vous écrivez, c'est dans la charte.</span><span class="only-en" lang="en">I built a tool with the brand guidelines already in it (colours, typography). You pick a template, you type, and it stays on brand.</span></dd></div>
<div class="is-result"><dt><span class="only-fr" lang="fr">Résultat</span><span class="only-en" lang="en">Result</span></dt><dd><span class="only-fr" lang="fr">10 à 15&nbsp;min par visuel, même si vous n'êtes pas designer.</span><span class="only-en" lang="en">10 to 15&nbsp;min per visual, even if you're not a designer.</span></dd></div>
</dl>

{%- comment -%} <!-- TODO Ale: capture anonymisée -->
Brand B mode: the old capture shows the "Brand A" button as active. Take it again, put it in assets/img/tools/,
then move this line out of the comment:
{% raw %}{% include case/figure.html src="/assets/img/tools/social-generator-brand-b-ui.webp" w=1680 h=1150 alt="The same visual generator in Brand B mode: the interface and the visual take on the colours and typefaces of the other brand" alt_fr="Le même générateur de visuels en mode Brand B : l'interface et le visuel prennent les couleurs et les typographies de l'autre marque" %}{% endraw %}
{%- endcomment -%}

<h2><span class="only-fr" lang="fr">Éditeur de personnalisation</span><span class="only-en" lang="en">Personalisation editor</span></h2>

<dl class="tool-steps">
<div><dt><span class="only-fr" lang="fr">Problème</span><span class="only-en" lang="en">Problem</span></dt><dd><span class="only-fr" lang="fr">Le fabricant imposait un format précis pour les porte-clés et stickers personnalisés.</span><span class="only-en" lang="en">The manufacturer required a precise format for personalised key rings and stickers.</span></dd></div>
<div><dt><span class="only-fr" lang="fr">Ce que j'ai fait</span><span class="only-en" lang="en">What I did</span></dt><dd><span class="only-fr" lang="fr">J'ai construit un éditeur adapté à ses déclinaisons, pour que la gérante compose elle-même messages et designs.</span><span class="only-en" lang="en">I built an editor around the manufacturer's formats, so the shop manager could design her own messages.</span></dd></div>
<div class="is-result"><dt><span class="only-fr" lang="fr">Résultat</span><span class="only-en" lang="en">Result</span></dt><dd><span class="only-fr" lang="fr">Utilisé pour le lancement d'une nouvelle boutique.</span><span class="only-en" lang="en">Used to launch a new shop.</span></dd></div>
</dl>

{%- comment -%} <!-- TODO Ale: capture anonymisée -->
Put the image in assets/img/tools/, set w and h, then move this line out of the comment:
{% raw %}{% include case/figure.html src="/assets/img/tools/in-house-editor.webp" w=0 h=0 alt="The personalisation editor, with a key ring being designed" alt_fr="L'éditeur de personnalisation, avec un porte-clés en cours de création" %}{% endraw %}
{%- endcomment -%}

<h2><span class="only-fr" lang="fr">Autres outils</span><span class="only-en" lang="en">Other tools</span></h2>

<p class="only-fr" lang="fr">Un générateur de contrats internes, et la connexion sécurisée d'un assistant IA à l'API du CMS (RGPD).</p>
<p class="only-en" lang="en">An internal contract generator, and the secure connection of an AI assistant to the CMS API (GDPR).</p>

<p class="c-closing only-fr" lang="fr">Si vous voulez en parler, <a href="/contact/">écrivez-moi</a>.</p>
<p class="c-closing only-en" lang="en">If you want to talk about it, <a href="/en/contact/">write to me</a>.</p>
