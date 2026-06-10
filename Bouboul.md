# Gestion de Stock — Backend (Code Source Complet)

> Système de gestion de stock pour pièces détachées  
> Stack : Node.js · TypeScript · Express · Supabase · Redis (Upstash) · Resend

---

## Table des matières

1. [backend/package.json](#backendpackagejson)
2. [backend/src/config/env.ts](#backendsrcconfigenvts)
3. [backend/src/db/schema.sql](#backendsrcdbschemasql)
4. [backend/src/db/rpc.sql](#backendsrcdbrpcsql)
5. [backend/src/middlewares/auth.ts](#backendsrcmiddlewaresauthts)
6. [backend/src/middlewares/rateLimit.ts](#backendsrcmiddlewaresratelimitts)

---

## `backend/package.json`

```json
{
  "name": "gestion-stock-backend",
  "version": "1.0.0",
  "description": "Backend gestion de stock pièces détachées",
  "main": "dist/app.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/app.js",
    "dev": "ts-node-dev --respawn --transpile-only src/app.ts",
    "lint": "eslint src --ext .ts",
    "format": "prettier --write src"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.39.0",
    "@upstash/redis": "^1.28.0",
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.6",
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "express-rate-limit": "^7.1.5",
    "express-validator": "^7.0.1",
    "helmet": "^7.1.0",
    "jsonwebtoken": "^9.0.2",
    "multer": "^1.4.5-lts.1",
    "pdfkit": "^0.14.0",
    "rate-limit-redis": "^4.2.0",
    "resend": "^2.0.0",
    "sharp": "^0.33.1",
    "uuid": "^9.0.0",
    "zod": "^3.22.4"
  },
  "devDependencies": {
    "@types/bcryptjs": "^2.4.6",
    "@types/cookie-parser": "^1.4.6",
    "@types/cors": "^2.8.17",
    "@types/express": "^4.17.21",
    "@types/jsonwebtoken": "^9.0.5",
    "@types/multer": "^1.4.11",
    "@types/node": "^20.10.0",
    "@types/pdfkit": "^0.13.3",
    "@types/uuid": "^9.0.7",
    "@typescript-eslint/eslint-plugin": "^6.13.0",
    "@typescript-eslint/parser": "^6.13.0",
    "eslint": "^8.54.0",
    "prettier": "^3.1.0",
    "ts-node-dev": "^2.0.0",
    "typescript": "^5.3.2"
  }
}
```

---

## `backend/src/config/env.ts`

```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.string().default('4000'),
  SUPABASE_URL: z.string().url('SUPABASE_URL doit être une URL valide'),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(10, 'SUPABASE_SERVICE_ROLE_KEY manquant'),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET doit faire au moins 32 caractères'),
  JWT_EXPIRES_IN: z.string().default('8h'),
  REFRESH_TOKEN_EXPIRES_DAYS: z.string().default('7'),
  UPSTASH_REDIS_REST_URL: z.string().url('UPSTASH_REDIS_REST_URL doit être une URL valide'),
  UPSTASH_REDIS_REST_TOKEN: z.string().min(10, 'UPSTASH_REDIS_REST_TOKEN manquant'),
  RESEND_API_KEY: z.string().min(10, 'RESEND_API_KEY manquant'),
  RESEND_FROM_EMAIL: z.string().email('RESEND_FROM_EMAIL doit être un email valide'),
  OWNER_EMAIL: z.string().email('OWNER_EMAIL doit être un email valide'),
  FRONTEND_URL: z.string().url('FRONTEND_URL doit être une URL valide'),
  RESET_TOKEN: z.string().min(32, 'RESET_TOKEN doit faire au moins 32 caractères'),
  COMMANDE_SEUIL_REPETITIONS: z.string().default('10'),
});

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error('❌ Variables d\'environnement invalides :');
  parsed.error.issues.forEach((issue) => {
    console.error(`  - ${issue.path.join('.')}: ${issue.message}`);
  });
  process.exit(1);
}

export const env = parsed.data;
export type Env = typeof env;
```

---

## `backend/src/db/schema.sql`

```sql
-- ============================================================
-- SCHÉMA COMPLET — Gestion de stock pièces détachées
-- ============================================================

-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================
-- TABLE magasins
-- ============================================================
CREATE TABLE IF NOT EXISTS magasins (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  nom VARCHAR(100) NOT NULL UNIQUE,
  code_hash VARCHAR(255) NOT NULL,
  proprietaire_email VARCHAR(255) NOT NULL,
  actif BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- TABLE employes
-- ============================================================
CREATE TABLE IF NOT EXISTS employes (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  reference VARCHAR(20) NOT NULL UNIQUE,
  nom VARCHAR(100) NOT NULL,
  magasin_id UUID NOT NULL REFERENCES magasins(id) ON DELETE RESTRICT,
  actif BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- TABLE pieces
-- ============================================================
CREATE TABLE IF NOT EXISTS pieces (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  reference VARCHAR(50) NOT NULL,
  designation VARCHAR(200) NOT NULL,
  prix NUMERIC(12,2) NOT NULL CHECK (prix >= 0),
  quantite INTEGER NOT NULL DEFAULT 0 CHECK (quantite >= 0),
  seuil_alerte INTEGER NOT NULL DEFAULT 5 CHECK (seuil_alerte >= 0),
  magasin_id UUID NOT NULL REFERENCES magasins(id) ON DELETE RESTRICT,
  photo_path VARCHAR(500),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(reference, magasin_id)
);

-- ============================================================
-- TABLE transactions
-- ============================================================
CREATE TABLE IF NOT EXISTS transactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  type VARCHAR(10) NOT NULL CHECK (type IN ('entree', 'sortie')),
  piece_id UUID NOT NULL REFERENCES pieces(id) ON DELETE RESTRICT,
  magasin_id UUID NOT NULL REFERENCES magasins(id) ON DELETE RESTRICT,
  employe_id UUID REFERENCES employes(id) ON DELETE RESTRICT,
  quantite INTEGER NOT NULL CHECK (quantite > 0),
  prix_unitaire NUMERIC(12,2) NOT NULL CHECK (prix_unitaire >= 0),
  numero_quittance VARCHAR(50) NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- TABLE audit_logs (immuable)
-- ============================================================
CREATE TABLE IF NOT EXISTS audit_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  action VARCHAR(100) NOT NULL,
  magasin_id UUID,
  user_id UUID,
  role VARCHAR(20),
  ip_hash VARCHAR(64),
  user_agent TEXT,
  payload JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- TABLE alertes
-- ============================================================
CREATE TABLE IF NOT EXISTS alertes (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  piece_id UUID NOT NULL REFERENCES pieces(id) ON DELETE CASCADE,
  magasin_id UUID NOT NULL REFERENCES magasins(id) ON DELETE CASCADE,
  quantite_actuelle INTEGER NOT NULL,
  seuil INTEGER NOT NULL,
  vue BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- TABLE demandes_repetitives
-- Suivi des pièces demandées alors que le stock est à 0
-- Quand le compteur atteint COMMANDE_SEUIL_REPETITIONS,
-- une notification email est envoyée au propriétaire
-- ============================================================
CREATE TABLE IF NOT EXISTS demandes_repetitives (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  piece_id UUID NOT NULL REFERENCES pieces(id) ON DELETE CASCADE,
  magasin_id UUID NOT NULL REFERENCES magasins(id) ON DELETE CASCADE,
  compteur INTEGER NOT NULL DEFAULT 1,
  email_envoye BOOLEAN NOT NULL DEFAULT false,
  derniere_demande_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(piece_id, magasin_id)
);

-- ============================================================
-- INDEX
-- ============================================================
CREATE INDEX IF NOT EXISTS idx_pieces_magasin ON pieces(magasin_id);
CREATE INDEX IF NOT EXISTS idx_pieces_reference ON pieces(magasin_id, reference);
CREATE INDEX IF NOT EXISTS idx_transactions_magasin_date ON transactions(magasin_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_transactions_magasin_piece ON transactions(magasin_id, piece_id);
CREATE INDEX IF NOT EXISTS idx_audit_magasin_date ON audit_logs(magasin_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_alertes_magasin_date ON alertes(magasin_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_demandes_magasin ON demandes_repetitives(magasin_id);
CREATE INDEX IF NOT EXISTS idx_demandes_piece ON demandes_repetitives(piece_id);

-- ============================================================
-- TRIGGER updated_at sur pieces
-- ============================================================
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_pieces_updated_at ON pieces;
CREATE TRIGGER trg_pieces_updated_at
  BEFORE UPDATE ON pieces
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- ============================================================
-- TRIGGER alerte seuil bas
-- ============================================================
CREATE OR REPLACE FUNCTION verifier_seuil_alerte()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.quantite <= NEW.seuil_alerte THEN
    INSERT INTO alertes (piece_id, magasin_id, quantite_actuelle, seuil)
    VALUES (NEW.id, NEW.magasin_id, NEW.quantite, NEW.seuil_alerte);
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_verifier_seuil_alerte ON pieces;
CREATE TRIGGER trg_verifier_seuil_alerte
  AFTER UPDATE OF quantite ON pieces
  FOR EACH ROW EXECUTE FUNCTION verifier_seuil_alerte();

-- ============================================================
-- ROW LEVEL SECURITY
-- ============================================================
ALTER TABLE magasins ENABLE ROW LEVEL SECURITY;
ALTER TABLE employes ENABLE ROW LEVEL SECURITY;
ALTER TABLE pieces ENABLE ROW LEVEL SECURITY;
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE alertes ENABLE ROW LEVEL SECURITY;
ALTER TABLE demandes_repetitives ENABLE ROW LEVEL SECURITY;

-- Politiques RLS : le service_role bypasse RLS (backend)
-- Les utilisateurs anon et authenticated sont bloqués par défaut

-- audit_logs : INSERT autorisé pour authenticated, SELECT pour employeur
CREATE POLICY audit_insert ON audit_logs
  FOR INSERT TO authenticated WITH CHECK (true);

CREATE POLICY audit_select ON audit_logs
  FOR SELECT TO authenticated
  USING (magasin_id::text = current_setting('app.magasin_id', true));

-- Toutes les autres tables : accès uniquement via service_role (backend)
-- RLS bloque tout accès direct depuis le client frontend

-- Génération de la référence employé
CREATE OR REPLACE FUNCTION generer_reference_employe(magasin_id UUID)
RETURNS VARCHAR AS $$
DECLARE
  prefix VARCHAR(3);
  seq INTEGER;
  ref VARCHAR(20);
BEGIN
  SELECT UPPER(LEFT(nom, 3)) INTO prefix FROM magasins WHERE id = magasin_id;
  SELECT COUNT(*) + 1 INTO seq FROM employes WHERE employes.magasin_id = generer_reference_employe.magasin_id;
  ref := prefix || '-EMP-' || LPAD(seq::text, 4, '0');
  RETURN ref;
END;
$$ LANGUAGE plpgsql;
```

---

## `backend/src/db/rpc.sql`

```sql
-- ============================================================
-- FONCTIONS RPC — Opérations atomiques
-- ============================================================

-- ============================================================
-- RPC : sortie_stock_atomique
-- Vérifie le stock, décrémente, insère la transaction
-- Retourne une erreur métier si stock insuffisant
-- ============================================================
CREATE OR REPLACE FUNCTION sortie_stock_atomique(
  p_piece_id UUID,
  p_magasin_id UUID,
  p_employe_id UUID,
  p_quantite INTEGER,
  p_numero_quittance VARCHAR(50)
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_piece RECORD;
  v_transaction_id UUID;
BEGIN
  -- Verrou exclusif sur la pièce pour éviter les courses
  SELECT id, designation, prix, quantite, magasin_id
  INTO v_piece
  FROM pieces
  WHERE id = p_piece_id AND magasin_id = p_magasin_id
  FOR UPDATE;

  IF NOT FOUND THEN
    RETURN jsonb_build_object('ok', false, 'code', 'PIECE_INTROUVABLE');
  END IF;

  IF v_piece.quantite < p_quantite THEN
    -- Enregistrer la demande répétitive (stock insuffisant ou zéro)
    INSERT INTO demandes_repetitives (piece_id, magasin_id, compteur, derniere_demande_at)
    VALUES (p_piece_id, p_magasin_id, 1, NOW())
    ON CONFLICT (piece_id, magasin_id)
    DO UPDATE SET
      compteur = demandes_repetitives.compteur + 1,
      derniere_demande_at = NOW(),
      email_envoye = CASE
        WHEN demandes_repetitives.email_envoye = true
          AND demandes_repetitives.compteur < 10 THEN false
        ELSE demandes_repetitives.email_envoye
      END;

    RETURN jsonb_build_object(
      'ok', false,
      'code', 'STOCK_INSUFFISANT',
      'disponible', v_piece.quantite
    );
  END IF;

  -- Décrémenter le stock
  UPDATE pieces
  SET quantite = quantite - p_quantite
  WHERE id = p_piece_id;

  -- Insérer la transaction
  INSERT INTO transactions (
    type, piece_id, magasin_id, employe_id,
    quantite, prix_unitaire, numero_quittance
  )
  VALUES (
    'sortie', p_piece_id, p_magasin_id, p_employe_id,
    p_quantite, v_piece.prix, p_numero_quittance
  )
  RETURNING id INTO v_transaction_id;

  -- Réinitialiser le compteur de demandes répétitives après succès
  UPDATE demandes_repetitives
  SET compteur = 0, email_envoye = false
  WHERE piece_id = p_piece_id AND magasin_id = p_magasin_id;

  RETURN jsonb_build_object(
    'ok', true,
    'transaction_id', v_transaction_id,
    'prix_unitaire', v_piece.prix
  );
END;
$$;

-- ============================================================
-- RPC : get_demandes_a_notifier
-- Retourne les pièces dont le compteur a atteint le seuil
-- et dont l'email n'a pas encore été envoyé
-- ============================================================
CREATE OR REPLACE FUNCTION get_demandes_a_notifier(p_seuil INTEGER, p_magasin_id UUID)
RETURNS TABLE (
  demande_id UUID,
  piece_id UUID,
  piece_reference VARCHAR,
  piece_designation VARCHAR,
  compteur INTEGER,
  derniere_demande_at TIMESTAMPTZ,
  proprietaire_email VARCHAR,
  magasin_nom VARCHAR
)
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  RETURN QUERY
  SELECT
    dr.id AS demande_id,
    dr.piece_id,
    p.reference AS piece_reference,
    p.designation AS piece_designation,
    dr.compteur,
    dr.derniere_demande_at,
    m.proprietaire_email,
    m.nom AS magasin_nom
  FROM demandes_repetitives dr
  JOIN pieces p ON p.id = dr.piece_id
  JOIN magasins m ON m.id = dr.magasin_id
  WHERE dr.magasin_id = p_magasin_id
    AND dr.compteur >= p_seuil
    AND dr.email_envoye = false;
END;
$$;

-- ============================================================
-- RPC : marquer_demande_notifiee
-- Marque une demande comme notifiée (email envoyé)
-- ============================================================
CREATE OR REPLACE FUNCTION marquer_demande_notifiee(p_demande_id UUID)
RETURNS VOID
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  UPDATE demandes_repetitives
  SET email_envoye = true
  WHERE id = p_demande_id;
END;
$$;

-- ============================================================
-- RPC : stats_periode
-- Statistiques des ventes pour une période
-- ============================================================
CREATE OR REPLACE FUNCTION stats_periode(
  p_magasin_id UUID,
  p_debut TIMESTAMPTZ,
  p_fin TIMESTAMPTZ
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_ca NUMERIC(12,2);
  v_nb_transactions INTEGER;
BEGIN
  SELECT
    COALESCE(SUM(quantite * prix_unitaire), 0),
    COUNT(*)
  INTO v_ca, v_nb_transactions
  FROM transactions
  WHERE magasin_id = p_magasin_id
    AND type = 'sortie'
    AND created_at BETWEEN p_debut AND p_fin;

  RETURN jsonb_build_object(
    'chiffre_affaires', v_ca,
    'nb_transactions', v_nb_transactions
  );
END;
$$;

-- ============================================================
-- RPC : top_pieces_mois
-- Top 5 des pièces les plus vendues ce mois
-- ============================================================
CREATE OR REPLACE FUNCTION top_pieces_mois(p_magasin_id UUID)
RETURNS TABLE (
  piece_id UUID,
  designation VARCHAR,
  reference VARCHAR,
  total_vendu BIGINT,
  chiffre_affaires NUMERIC
)
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  RETURN QUERY
  SELECT
    p.id AS piece_id,
    p.designation,
    p.reference,
    SUM(t.quantite) AS total_vendu,
    SUM(t.quantite * t.prix_unitaire) AS chiffre_affaires
  FROM transactions t
  JOIN pieces p ON p.id = t.piece_id
  WHERE t.magasin_id = p_magasin_id
    AND t.type = 'sortie'
    AND DATE_TRUNC('month', t.created_at) = DATE_TRUNC('month', NOW())
  GROUP BY p.id, p.designation, p.reference
  ORDER BY total_vendu DESC
  LIMIT 5;
END;
$$;

-- ============================================================
-- RPC : ventes_30_jours
-- Ventes agrégées par jour sur les 30 derniers jours
-- ============================================================
CREATE OR REPLACE FUNCTION ventes_30_jours(p_magasin_id UUID)
RETURNS TABLE (
  jour DATE,
  total_ventes NUMERIC,
  nb_transactions BIGINT
)
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  RETURN QUERY
  SELECT
    DATE(t.created_at) AS jour,
    SUM(t.quantite * t.prix_unitaire) AS total_ventes,
    COUNT(*) AS nb_transactions
  FROM transactions t
  WHERE t.magasin_id = p_magasin_id
    AND t.type = 'sortie'
    AND t.created_at >= NOW() - INTERVAL '30 days'
  GROUP BY DATE(t.created_at)
  ORDER BY jour ASC;
END;
$$;
```

---

## `backend/src/middlewares/auth.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { env } from '../config/env';
import { redis } from '../services/redis.service';

export interface JwtPayload {
  sub: string;
  magasin_id: string;
  role: 'employe' | 'employeur';
  nom: string;
  iat: number;
  exp: number;
}

declare global {
  namespace Express {
    interface Request {
      user?: JwtPayload;
    }
  }
}

export const requireAuth = async (
  req: Request,
  res: Response,
  next: NextFunction
): Promise<void> => {
  const authHeader = req.headers.authorization;

  if (!authHeader?.startsWith('Bearer ')) {
    res.status(401).json({ code: 'TOKEN_MANQUANT', message: 'Token d\'authentification manquant' });
    return;
  }

  const token = authHeader.substring(7);

  try {
    const payload = jwt.verify(token, env.JWT_SECRET) as JwtPayload;

    // Vérifier si la session a été révoquée dans Redis
    const revoked = await redis.get(`revoked:${payload.sub}:${payload.iat}`);
    if (revoked) {
      res.status(401).json({ code: 'SESSION_REVOQUEE', message: 'Session invalide, veuillez vous reconnecter' });
      return;
    }

    req.user = payload;
    next();
  } catch (err) {
    if (err instanceof jwt.TokenExpiredError) {
      res.status(401).json({ code: 'TOKEN_EXPIRE', message: 'Session expirée' });
      return;
    }
    res.status(401).json({ code: 'TOKEN_INVALIDE', message: 'Token invalide' });
  }
};

export const requireEmployeur = (
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  if (!req.user) {
    res.status(401).json({ code: 'NON_AUTHENTIFIE', message: 'Non authentifié' });
    return;
  }
  if (req.user.role !== 'employeur') {
    res.status(403).json({ code: 'ACCES_REFUSE', message: 'Accès réservé à l\'employeur' });
    return;
  }
  next();
};

export const requireMagasinMatch = (
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  if (!req.user) {
    res.status(401).json({ code: 'NON_AUTHENTIFIE', message: 'Non authentifié' });
    return;
  }
  // Le magasin_id vient TOUJOURS du JWT, jamais du body/params
  next();
};
```

---

## `backend/src/middlewares/rateLimit.ts`

> ⚠️ **Note** : ce fichier est tronqué dans la source — le contenu ci-dessous représente le début extrait, à compléter avec l'implémentation Redis rate-limit.

```typescript
import rateLimit from 'express-rate-limit';
import { RedisStore } from 'rate-limit-redis';
import { Redis } from '@upstash/redis';
import { env } from '../config/env';

// TODO: compléter l'initialisation du store Redis et les middlewares de rate limiting
```

---

## Notes de déploiement

### Variables d'environnement requises

| Variable | Description |
|---|---|
| `SUPABASE_URL` | URL de votre projet Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Clé service role Supabase (ne jamais exposer côté client) |
| `JWT_SECRET` | Clé secrète JWT (min. 32 caractères) |
| `JWT_EXPIRES_IN` | Durée de validité du token (défaut : `8h`) |
| `UPSTASH_REDIS_REST_URL` | URL REST Upstash Redis |
| `UPSTASH_REDIS_REST_TOKEN` | Token Upstash Redis |
| `RESEND_API_KEY` | Clé API Resend pour l'envoi d'emails |
| `RESEND_FROM_EMAIL` | Adresse expéditeur |
| `OWNER_EMAIL` | Email du propriétaire (notifications commandes) |
| `FRONTEND_URL` | URL du frontend (CORS) |
| `RESET_TOKEN` | Token de réinitialisation (min. 32 caractères) |
| `COMMANDE_SEUIL_REPETITIONS` | Seuil avant notification commande (défaut : `10`) |

### Ordre d'application du schéma SQL

```bash
# 1. Schéma principal (tables, index, triggers, RLS)
psql $DATABASE_URL -f backend/src/db/schema.sql

# 2. Fonctions RPC
psql $DATABASE_URL -f backend/src/db/rpc.sql
```

### Démarrage

```bash
cd backend
npm install
npm run dev        # développement
npm run build && npm start  # production
```
