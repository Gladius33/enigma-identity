# enigma-identity

Crate Rust autonome orienté production qui implémente **la création d’identité locale et le bootstrap X3DH** pour l’écosystème Enigma.

Ce crate est volontairement **autonome**, **entièrement testable** et **réutilisable** dans d’autres projets. Il couvre exclusivement le **bloc fonctionnel (1)** d’Enigma : identité et démarrage cryptographique de session.

---

## 1. Portée et responsabilités

`enigma-identity` prend en charge :

1. Création d’identité utilisateur locale (UUID + nom d’utilisateur)
2. Génération de l’identité cryptographique (Ed25519)
3. Génération d’une Signed PreKey (X25519) liée à l’identité
4. Publication d’un bundle public X3DH
5. Vérification d’un bundle X3DH distant
6. Bootstrap X3DH et dérivation d’un secret partagé

Ce crate **ne gère pas** :

* le réseau
* la persistance des données
* le chiffrement de messages
* le Double Ratchet
* la signalisation

Il fournit le **socle de confiance cryptographique** pour les couches supérieures d’Enigma.

---

## 2. Vue d’ensemble architecturale

```
+------------------+        +------------------+
|  LocalIdentity   |        |  RemoteIdentity  |
|------------------|        |------------------|
| Ed25519 keypair  |        |  X3DH Bundle     |
| X25519 PreKey    |<------>|  (public only)   |
| UUID / username  |        |                  |
+--------+---------+        +--------+---------+
         |                           |
         | X3DH Initiation           | X3DH Response
         v                           v
                SharedSecret (32 bytes)
```

Le `SharedSecret` produit sert à alimenter :

* des moteurs AEAD
* des clés racines de Double Ratchet
* l’authentification de session

---

## 3. API publique

### Types principaux

| Type                | Rôle                               |
| ------------------- | ---------------------------------- |
| `LocalIdentity`     | Identité locale + secrets          |
| `LocalUser`         | Référence locale stable            |
| `X3dhBundle`        | Données publiques pour les pairs   |
| `X3dhInitiation`    | Message de poignée initiateur      |
| `X3dhResponderKeys` | Clés privées côté répondant        |
| `SharedSecret`      | Secret symétrique dérivé           |

### Fonctions principales

| Fonction                         | Rôle                              |
| -------------------------------- | --------------------------------- |
| `LocalIdentity::new()`           | Créer une identité locale         |
| `LocalIdentity::bundle()`        | Exporter le bundle X3DH public    |
| `LocalIdentity::verify_bundle()` | Vérifier un bundle distant        |
| `x3dh_initiate()`                | Initier la poignée X3DH           |
| `x3dh_respond()`                 | Répondre à la poignée X3DH        |

---

## 4. Modèle d’identité

### 4.1 LocalUser

```rust
pub struct LocalUser {
    pub uuid: Uuid,
    pub username: String,
}
```

* `uuid` est généré localement et n’est pas divulgué
* `username` est l’identifiant lisible (futur `@user`)

---

### 4.2 LocalIdentity

`LocalIdentity` détient **tout le matériel privé**.

Il contient :

* une paire Ed25519 (identité)
* une Signed PreKey X25519 (statique)
* la signature liant PreKey → identité

Création :

```rust
let id = LocalIdentity::new("alice")?;
```

Contraintes :

* nom non vide
* longueur maximale : 64 caractères

---

## 5. Bundle X3DH

### 5.1 Structure

```rust
pub struct X3dhBundle {
    pub username: String,
    pub identity_public_key: [u8; 32],
    pub signed_prekey_public_key: [u8; 32],
    pub signed_prekey_signature: [u8; 64],
}
```

Cette structure est **totalement publique** et destinée à être :

* stockée sur des nœuds
* distribuée sur le réseau
* vérifiée avant tout accord de clé

---

### 5.2 Vérification

La vérification garantit :

1. nom d’utilisateur valide
2. Signed PreKey signée par la clé d’identité
3. liaison cryptographique identité/PreKey

```rust
LocalIdentity::verify_bundle(&bundle)?;
```

Tout bundle invalide doit être rejeté.

---

## 6. Poignée X3DH

Implémentation **réduite et déterministe** de X3DH pour le bootstrap.

### 6.1 Initiateur

```rust
let (init, secret) = x3dh_initiate(&remote_bundle)?;
```

Étapes :

1. Vérifier le bundle
2. Générer une paire X25519 éphémère
3. Diffie–Hellman avec la Signed PreKey distante
4. Dériver le secret via HKDF-SHA256

L’initiateur envoie :

```rust
X3dhInitiation {
    initiator_ephemeral_public_key
}
```

---

### 6.2 Répondant

```rust
let secret = x3dh_respond(&responder_keys, &init)?;
```

Étapes :

1. Récupérer la clé publique éphémère
2. Diffie–Hellman avec sa Signed PreKey
3. Dériver le même secret via HKDF

---

## 7. SharedSecret

```rust
pub struct SharedSecret([u8; 32]);
```

Caractéristiques :

* clé symétrique 256 bits
* effacement automatique à la destruction
* prête à alimenter AEAD / Ratchet

---

## 8. Choix cryptographiques

| Composant      | Algorithme |
| -------------- | ---------- |
| Clés identité  | Ed25519    |
| Accord de clé  | X25519     |
| KDF            | HKDF-SHA256|
| Entropie       | RNG du système |

Primitives modernes, constantes en temps et sûres en mémoire.

---

## 9. Garanties de sécurité

Apports :

* Authenticité de l’identité (Ed25519)
* Authenticité de la PreKey (signature)
* Secret de transmission (DH éphémère)
* Résistance à l’usurpation
* Dérivation déterministe du secret

Limitations :

* Pas de sécurité post-compromission
* Pas d’authentification des messages
* Pas de protection anti-rejeu

Ces aspects relèvent des couches supérieures.

---

## 10. Tests

Chaque responsabilité fonctionnelle possède ses tests.

### Identité

* création
* génération d’UUID
* validation du nom
* vérification du bundle
* détection de falsification

### X3DH

* égalité du secret partagé
* rejet d’un bundle invalide

Exécution :

```bash
cargo test
```

---

## 11. Intégration

Flux typique :

1. Créer `LocalIdentity`
2. Publier `X3dhBundle`
3. Résoudre le bundle pair
4. Effectuer X3DH
5. Injecter `SharedSecret` dans :

   * un moteur AEAD
   * la clé racine Double Ratchet

Ce crate peut être importé tel quel par :

* applications de messagerie
* protocoles P2P
* transports sécurisés
* systèmes embarqués

---

## 12. Versionnement et stabilité

* API minimale
* Ruptures uniquement pour mises à jour crypto
* Aucun état global caché

---

## 13. Lien avec Enigma

Ce crate couvre **Bloc 1 : Identité & Bootstrap**.

Blocs suivants :

* Bloc 2 : `enigma-ratchet`
* Bloc 3 : `enigma-aead`
* Bloc 4 : `enigma-transport`
* Bloc 5 : `enigma-node-protocol`

Chaque bloc reste testable et remplaçable indépendamment.

---

## 14. Philosophie

* La cryptographie avant le réseau
* État explicite, pas de magie
* Aucun état global mutable
* Chaque octet compte
* Testable isolément

---