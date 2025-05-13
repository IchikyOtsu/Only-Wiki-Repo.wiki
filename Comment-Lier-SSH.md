<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Déploiement GitHub via clés SSH&nbsp;– Guide complet &amp; Cheatsheet</h1>
<blockquote>
<p><strong>Objectif&nbsp;:</strong> Disposer d’un pense‑bête exhaustif pour générer, gérer et utiliser des <strong>clés&nbsp;SSH</strong> lors des déploiements GitHub, qu’il s’agisse d’un <strong>compte utilisateur</strong>, d’une <strong>organisation</strong> ou d’un <strong>dépôt</strong>. Toutes les bonnes pratiques de sécurité sont incluses.</p>
</blockquote>
<hr>
<h2>1. Pourquoi utiliser SSH&nbsp;?</h2>
<ul>
<li>
<p>Chiffrement fort pendant le transport.</p>
</li>
<li>
<p>Authentification par <strong>clé publique</strong>&nbsp;: pas de mot de passe stocké en clair.</p>
</li>
<li>
<p>Possibilité de restreindre chaque clé à un périmètre (repo ou orga).</p>
</li>
<li>
<p>Facilement <strong>automatisable</strong> dans un script, un serveur CI/CD ou GitHub&nbsp;Actions.</p>
</li>
</ul>
<hr>
<h2>2. Choisir le bon type de clé</h2>

Algorithme | Pour quoi ? | Avantage | Remarque sécurité
-- | -- | -- | --
ed25519 | Cas général | Petit, rapide, très sûr |  
ed25519-sk | Clé hardware (YubiKey, SoloKey…) | Impossible d’extraire la clé privée ; protection par PIN |  
rsa‑4096 | Compatibilité avec vieux systèmes | Long à générer/signature plus lente |  
ecdsa‑sk | Variante hardware basée sur ECDSA | Similaire à ed25519-sk |  


<p><strong>Recommandé&nbsp;:</strong> <code inline="">ed25519</code> pour les serveurs, <code inline="">ed25519-sk</code> pour les humains.</p>
<hr>
<h2>3. Générer et protéger sa clé privée</h2>
<pre><code class="language-bash"># Générer une clé ED25519 protégée par phrase secrète (passphrase)
ssh-keygen -t ed25519 -C "git@github.com:&lt;votre-utilisateur&gt;" -f ~/.ssh/id_github_ed25519 -a 100
# ⚙️  Options clés
#  -C  : commentaire
#  -a  : nombre d’itérations KDF (100+ recommandé)
#  -f  : chemin du fichier résultat
</code></pre>
<ul>
<li>
<p><strong>Toujours</strong> définir une <em>passphrase</em> (utiliser un gestionnaire de mots de passe).</p>
</li>
<li>
<p>Stocker la clé privée hors dépôt (chmod&nbsp;600).</p>
</li>
<li>
<p>Sauvegarde cryptée hors‑ligne.</p>
</li>
</ul>
<h3>3.1. Générer une clé hardware (YubiKey)</h3>
<pre><code class="language-bash">ssh-keygen -t ed25519-sk -O resident -C "yubikey‑prod"
</code></pre>
<hr>
<h2>4. Charger la clé dans l’agent SSH</h2>
<pre><code class="language-bash"># Démarrer l’agent (Linux/macOS)
eval "$(ssh-agent -s)"

# Ajouter la clé (chargement mémoire uniquement)
ssh-add ~/.ssh/id_github_ed25519
</code></pre>
<ul>
<li>
<p>Sur macOS, le Trousseau peut conserver la passphrase.</p>
</li>
<li>
<p>Sur Windows, utiliser <strong>OpenSSH Agent</strong> ou <strong>Pageant</strong> (PuTTY).</p>
</li>
</ul>
<hr>
<h2>5. Enregistrer la clé sur GitHub</h2>
<h3>5.1. Clé <strong>utilisateur</strong> (personnelle)</h3>
<pre><code class="language-bash">gh ssh-key add ~/.ssh/id_github_ed25519.pub --title "MBP‑Perso 2025"
</code></pre>
<ul>
<li>
<p>Interface Web&nbsp;: **Settings › SSH and GPG keys › **<em><strong>New&nbsp;SSH&nbsp;key</strong></em>.</p>
</li>
<li>
<p>Portée&nbsp;: <strong>tous</strong> vos dépôts personnels + dépôts orga où vous avez accès.</p>
</li>
</ul>
<h3>5.2. <strong>Deploy&nbsp;key</strong> de dépôt (single‑repo)</h3>
<p><em>Dans le dépôt&nbsp;:</em> <strong>Settings › Deploy&nbsp;keys › Add&nbsp;key</strong><br>
Cocher <strong>Allow&nbsp;write</strong> <em>uniquement</em> si besoin de <code inline="">git push</code>.</p>
<pre><code class="language-bash"># API (exemple)
gh api repos/:owner/:repo/keys \
  -f title="CI‑Prod" \
  -f key="$(cat ~/.ssh/ci_prod.pub)" \
  -F read_only=true
</code></pre>
<h3>5.3. <strong>Deploy&nbsp;key</strong> d’organisation (multi‑repo) <em>(GitHub&nbsp;Enterprise Cloud ≥&nbsp;2023)</em></h3>
<ol>
<li>
<p>Org › <strong>Settings › Security › Deploy&nbsp;keys</strong></p>
</li>
<li>
<p><em>New&nbsp;Deploy&nbsp;key</em> → Choisir portée <code inline="">All repositories</code> ou seulement certains.</p>
</li>
<li>
<p>Rotation possible via API/gh&nbsp;CLI.</p>
</li>
</ol>
<hr>
<h2>6. Gérer plusieurs clés&nbsp;/ environnements</h2>
<p>Créez un fichier <code inline="">~/.ssh/config</code>&nbsp;:</p>
<pre><code class="language-sshconfig"># Clé perso (lecture/écriture)
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_ed25519
    IdentitiesOnly yes

# CI ‑ clé de déploiement read‑only
Host github.com-ci-prod
    HostName github.com
    User git
    IdentityFile /etc/ci_keys/prod_ro
    IdentitiesOnly yes
</code></pre>
<p>Utilisation&nbsp;:</p>
<pre><code class="language-bash">git clone git@github.com-personal:&lt;user&gt;/&lt;repo&gt;.git
git clone git@github.com-ci-prod:&lt;org&gt;/&lt;repo&gt;.git
</code></pre>
<hr>
<h2>7. Automatiser les déploiements</h2>
<h3>7.1. GitHub&nbsp;Actions ➜ serveur privé</h3>
<pre><code class="language-yaml"># .github/workflows/deploy.yml (extrait)
- name: Configure SSH
  run: |
    mkdir -p ~/.ssh
    echo "${{ secrets.SSH_PRIVATE_KEY }}" &gt; ~/.ssh/id_deploy
    chmod 600 ~/.ssh/id_deploy
    ssh-keyscan -H example.com &gt;&gt; ~/.ssh/known_hosts

- name: Deploy
  run: rsync -az --delete ./dist/ user@example.com:/var/www/html
</code></pre>
<ul>
<li>
<p>Stocker la <strong>clé privée chiffrée</strong> dans <code inline="">secrets.SSH_PRIVATE_KEY</code>.</p>
</li>
<li>
<p>Ajouter le fingerprint du serveur avec <code inline="">ssh-keyscan</code> pour éviter le <em>MITM</em>.</p>
</li>
</ul>
<h3>7.2. Serveur CI externe (Jenkins, GitLab&nbsp;CI)</h3>
<ul>
<li>
<p>Installer la clé deploy dans <code inline="">/var/lib/jenkins/.ssh/</code>.</p>
</li>
<li>
<p>Restreindre l’utilisateur système (pas de <strong>sudo</strong>).</p>
</li>
<li>
<p>Configurer une clé <strong>read‑only</strong> quand un <code inline="">git pull</code> suffit.</p>
</li>
</ul>
<hr>
<h2>8. Rotation &amp; révocation</h2>
<ol>
<li>
<p>Générez la nouvelle clé.</p>
</li>
<li>
<p>Ajoutez‑la <strong>avant</strong> de retirer l’ancienne.</p>
</li>
<li>
<p>Mettez à jour <code inline="">~/.ssh/config</code>, secrets CI, YubiKey, etc.</p>
</li>
<li>
<p>Supprimez l’ancienne clé de GitHub.</p>
</li>
<li>
<p>Conservez‑la hors‑ligne 30&nbsp;jours si rollback possible.</p>
</li>
</ol>
<hr>
<h2>9. Advanced security checklist</h2>
<ul>
<li>
<p><strong>Hardware‑backed keys for humans</strong>: use <strong>ED25519‑sk</strong> or <strong>ECDSA‑sk</strong> – the private key never leaves the token, stopping phishing‑based key theft.</p>
</li>
<li>
<p><strong>Strong passphrases</strong> (≥ 20 characters, random) and load keys into the SSH agent only when required.</p>
</li>
<li>
<p><strong>Isolate keys per environment</strong>: separate <em>dev</em>, <em>staging</em>, and <em>production</em> keys.</p>
</li>
<li>
<p><strong>Isolate keys per automation</strong>: each CI/CD system (GitHub&nbsp;Actions, Jenkins, GitLab&nbsp;CI…) gets its own dedicated key pair.</p>
</li>
<li>
<p><strong>Disable&nbsp;<code inline="">Allow write</code></strong> on deploy keys unless a push is strictly necessary.</p>
</li>
<li>
<p><strong>Organisation hardening</strong>: disable automatic creation of new deploy keys and approve them case‑by‑case.</p>
</li>
<li>
<p><strong>Verify server fingerprints</strong> regularly: <code inline="">ssh -T git@github.com</code> and compare against the published RSA‑SHA512 root fingerprint.</p>
</li>
<li>
<p><strong>Monthly audits</strong>:</p>
<pre><code class="language-bash">gh ssh-key list
gh api orgs/&lt;org&gt;/keys
</code></pre>
</li>
<li>
<p><strong>Expiration &amp; rotation policy</strong>: set expiry dates, automate key rotation, and purge expired keys.</p>
</li>
<li>
<p><strong>Production logging</strong>: log every <code inline="">git push</code>, tag, or release on production repositories and store logs centrally.</p>
</li>
</ul>
<hr>
<h2>10. Cheat Sheet ultra‑rapide</h2>
<pre><code class="language-bash"># Générer clé
ssh-keygen -t ed25519 -C "git@github.com" -f ~/.ssh/id_ed25519 -a 100
# Ajouter à l’agent
ssh-add ~/.ssh/id_ed25519
# Tester
ssh -T git@github.com
# Ajouter la clé via CLI
gh ssh-key add ~/.ssh/id_ed25519.pub -t "MBP 2025"
# Ajouter Deploy key (read‑only)
gh api repos/:owner/:repo/keys -f title="CI_RO" -f key="$(cat id_ci.pub)" -F read_only=true
# Forcer l’usage d’une clé
GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ci -F /dev/null" git clone git@github.com:&lt;org&gt;/&lt;repo&gt;.git
</code></pre>
<hr>
<h2>11. Ressources</h2>
<ul>
<li>
<p><a href="https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys">GitHub&nbsp;Docs&nbsp;– Managing deploy keys</a></p>
</li>
<li>
<p><a href="https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/restricting-deploy-keys-in-your-organization">GitHub&nbsp;Docs&nbsp;– Restricting deploy keys in your organization</a></p>
</li>
<li>
<p><a href="https://man.openbsd.org/ssh-agent">SSH‑Agent manpage</a></p>
</li>
<li>
<p><a href="https://www.openssh.com/releasenotes.html">OpenSSH 9.0 Release&nbsp;notes</a></p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Déploiement GitHub via clés SSH – Guide complet & Cheatsheet

> **Objectif :** Disposer d’un pense‑bête exhaustif pour générer, gérer et utiliser des **clés SSH** lors des déploiements GitHub, qu’il s’agisse d’un **compte utilisateur**, d’une **organisation** ou d’un **dépôt**. Toutes les bonnes pratiques de sécurité sont incluses.

---

## 1. Pourquoi utiliser SSH ?

* Chiffrement fort pendant le transport.
* Authentification par **clé publique** : pas de mot de passe stocké en clair.
* Possibilité de restreindre chaque clé à un périmètre (repo ou orga).
* Facilement **automatisable** dans un script, un serveur CI/CD ou GitHub Actions.

---

## 2. Choisir le bon type de clé

| Algorithme   | Pour quoi ?                          | Avantage                                                 | Remarque sécurité |
| ------------ | ------------------------------------ | -------------------------------------------------------- | ----------------- |
| `ed25519`    | Cas général                          | Petit, rapide, très sûr                                  |                   |
| `ed25519-sk` | Clé **hardware** (YubiKey, SoloKey…) | Impossible d’extraire la clé privée ; protection par PIN |                   |
| `rsa‑4096`   | Compatibilité avec vieux systèmes    | Long à générer/signature plus lente                      |                   |
| `ecdsa‑sk`   | Variante hardware basée sur ECDSA    | Similaire à `ed25519-sk`                                 |                   |

**Recommandé :** `ed25519` pour les serveurs, `ed25519-sk` pour les humains.

---

## 3. Générer et protéger sa clé privée

```bash
# Générer une clé ED25519 protégée par phrase secrète (passphrase)
ssh-keygen -t ed25519 -C "git@github.com:<votre-utilisateur>" -f ~/.ssh/id_github_ed25519 -a 100
# ⚙️  Options clés
#  -C  : commentaire
#  -a  : nombre d’itérations KDF (100+ recommandé)
#  -f  : chemin du fichier résultat
```

* **Toujours** définir une *passphrase* (utiliser un gestionnaire de mots de passe).
* Stocker la clé privée hors dépôt (chmod 600).
* Sauvegarde cryptée hors‑ligne.

### 3.1. Générer une clé hardware (YubiKey)

```bash
ssh-keygen -t ed25519-sk -O resident -C "yubikey‑prod"
```

---

## 4. Charger la clé dans l’agent SSH

```bash
# Démarrer l’agent (Linux/macOS)
eval "$(ssh-agent -s)"

# Ajouter la clé (chargement mémoire uniquement)
ssh-add ~/.ssh/id_github_ed25519
```

* Sur macOS, le Trousseau peut conserver la passphrase.
* Sur Windows, utiliser **OpenSSH Agent** ou **Pageant** (PuTTY).

---

## 5. Enregistrer la clé sur GitHub

### 5.1. Clé **utilisateur** (personnelle)

```bash
gh ssh-key add ~/.ssh/id_github_ed25519.pub --title "MBP‑Perso 2025"
```

* Interface Web : \*\*Settings › SSH and GPG keys › \*\****New SSH key***.
* Portée : **tous** vos dépôts personnels + dépôts orga où vous avez accès.

### 5.2. **Deploy key** de dépôt (single‑repo)

*Dans le dépôt :* **Settings › Deploy keys › Add key**
Cocher **Allow write** *uniquement* si besoin de `git push`.

```bash
# API (exemple)
gh api repos/:owner/:repo/keys \
  -f title="CI‑Prod" \
  -f key="$(cat ~/.ssh/ci_prod.pub)" \
  -F read_only=true
```

### 5.3. **Deploy key** d’organisation (multi‑repo) *(GitHub Enterprise Cloud ≥ 2023)*

1. Org › **Settings › Security › Deploy keys**
2. *New Deploy key* → Choisir portée `All repositories` ou seulement certains.
3. Rotation possible via API/gh CLI.

---

## 6. Gérer plusieurs clés / environnements

Créez un fichier `~/.ssh/config` :

```sshconfig
# Clé perso (lecture/écriture)
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_ed25519
    IdentitiesOnly yes

# CI ‑ clé de déploiement read‑only
Host github.com-ci-prod
    HostName github.com
    User git
    IdentityFile /etc/ci_keys/prod_ro
    IdentitiesOnly yes
```

Utilisation :

```bash
git clone git@github.com-personal:<user>/<repo>.git
git clone git@github.com-ci-prod:<org>/<repo>.git
```

---

## 7. Automatiser les déploiements

### 7.1. GitHub Actions ➜ serveur privé

```yaml
# .github/workflows/deploy.yml (extrait)
- name: Configure SSH
  run: |
    mkdir -p ~/.ssh
    echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_deploy
    chmod 600 ~/.ssh/id_deploy
    ssh-keyscan -H example.com >> ~/.ssh/known_hosts

- name: Deploy
  run: rsync -az --delete ./dist/ user@example.com:/var/www/html
```

* Stocker la **clé privée chiffrée** dans `secrets.SSH_PRIVATE_KEY`.
* Ajouter le fingerprint du serveur avec `ssh-keyscan` pour éviter le *MITM*.

### 7.2. Serveur CI externe (Jenkins, GitLab CI)

* Installer la clé deploy dans `/var/lib/jenkins/.ssh/`.
* Restreindre l’utilisateur système (pas de **sudo**).
* Configurer une clé **read‑only** quand un `git pull` suffit.

---

## 8. Rotation & révocation

1. Générez la nouvelle clé.
2. Ajoutez‑la **avant** de retirer l’ancienne.
3. Mettez à jour `~/.ssh/config`, secrets CI, YubiKey, etc.
4. Supprimez l’ancienne clé de GitHub.
5. Conservez‑la hors‑ligne 30 jours si rollback possible.

---

## 9. Advanced security checklist

* **Hardware‑backed keys for humans**: use **ED25519‑sk** or **ECDSA‑sk** – the private key never leaves the token, stopping phishing‑based key theft.
* **Strong passphrases** (≥ 20 characters, random) and load keys into the SSH agent only when required.
* **Isolate keys per environment**: separate *dev*, *staging*, and *production* keys.
* **Isolate keys per automation**: each CI/CD system (GitHub Actions, Jenkins, GitLab CI…) gets its own dedicated key pair.
* **Disable `Allow write`** on deploy keys unless a push is strictly necessary.
* **Organisation hardening**: disable automatic creation of new deploy keys and approve them case‑by‑case.
* **Verify server fingerprints** regularly: `ssh -T git@github.com` and compare against the published RSA‑SHA512 root fingerprint.
* **Monthly audits**:

  ```bash
  gh ssh-key list
  gh api orgs/<org>/keys
  ```
* **Expiration & rotation policy**: set expiry dates, automate key rotation, and purge expired keys.
* **Production logging**: log every `git push`, tag, or release on production repositories and store logs centrally.

---

## 10. Cheat Sheet ultra‑rapide

```bash
# Générer clé
ssh-keygen -t ed25519 -C "git@github.com" -f ~/.ssh/id_ed25519 -a 100
# Ajouter à l’agent
ssh-add ~/.ssh/id_ed25519
# Tester
ssh -T git@github.com
# Ajouter la clé via CLI
gh ssh-key add ~/.ssh/id_ed25519.pub -t "MBP 2025"
# Ajouter Deploy key (read‑only)
gh api repos/:owner/:repo/keys -f title="CI_RO" -f key="$(cat id_ci.pub)" -F read_only=true
# Forcer l’usage d’une clé
GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ci -F /dev/null" git clone git@github.com:<org>/<repo>.git
```

---

## 11. Ressources

* [[GitHub Docs – Managing deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
* [[GitHub Docs – Restricting deploy keys in your organization](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/restricting-deploy-keys-in-your-organization)](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/restricting-deploy-keys-in-your-organization)
* [[SSH‑Agent manpage](https://man.openbsd.org/ssh-agent)](https://man.openbsd.org/ssh-agent)
* [[OpenSSH 9.0 Release notes](https://www.openssh.com/releasenotes.html)](https://www.openssh.com/releasenotes.html)