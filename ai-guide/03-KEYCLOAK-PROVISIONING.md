# 03 - Keycloak Provisioning from NPL Protocols

## Overview

This guide explains how to **automatically generate Keycloak roles and users** based on the parties defined in your NPL protocols. The system analyzes all `@api` protocols to extract party names (like `pBank`, `pClient`, `pRelationshipManager`) and creates corresponding roles in Keycloak.

## Concept

### NPL Protocol Parties

In NPL, protocols declare parties in their signature:

```npl
protocol[pBank, pClient, pRelationshipManager] DogTraining(...) {
    // Protocol body
}
```

These parties (`pBank`, `pClient`, `pRelationshipManager`) represent **roles** in the system.

### Role Generation Strategy

1. **Extract all unique parties** from all `@api` protocols
2. **Create Keycloak roles** for each party (removing the `p` prefix)
3. **Create demo users** for each role
4. **Assign roles** to users

## Step 1: Analyze NPL Protocols

### Extract Parties

Scan all NPL files for protocol declarations:

```bash
# Find all protocol declarations
grep -r "protocol\[" npl/src/main/npl-1.0/

# Example output:
# protocol[pBank, pClient] DogTraining(...)
# protocol[pBank, pRelationshipManager] Trainer(...)
# protocol[pClient] TrainingSession(...)
```

**Parties found:**
- `pBank`
- `pClient`
- `pRelationshipManager`

**Roles to create:**
- `bank` (from `pBank`)
- `client` (from `pClient`)
- `relationshipManager` (from `pRelationshipManager`)

### Party Naming Convention

- **Prefix `p`** is removed: `pBank` → `bank`
- **CamelCase** is preserved: `pRelationshipManager` → `relationshipManager`
- **Service parties** (like `pFMP`, `pExConvert`) can be treated as service accounts

## Step 2: Generate Terraform Configuration

**File:** `keycloak-provisioning/terraform.tf`

### Base Configuration

```hcl
# Variables
variable "default_password" {
  type = string
}

variable "app_name" {
  type    = string
  default = "myapp"  # Replace with your app name - used for realm and client ID
}

variable "login_theme" {
  type    = string
  default = "keycloak"
}

# Provider
terraform {
  required_providers {
    keycloak = {
      source  = "mrparkers/keycloak"
      version = "~> 4.1.0"
    }
  }
}

provider "keycloak" {
  client_id     = "admin-cli"
  username  = var.keycloak_admin_username
  password  = var.keycloak_admin_password
  url       = var.keycloak_url
  # Note: tls_insecure is not supported by the provider - use HTTP for local dev
}

# Realm
resource "keycloak_realm" "realm" {
  realm                    = var.app_name
  ssl_required             = "none"
  reset_password_allowed   = true
  login_with_email_allowed = true
  registration_allowed     = false
  login_theme              = var.login_theme
}

# Default roles
resource "keycloak_default_roles" "default_roles" {
  realm_id      = keycloak_realm.realm.id
  default_roles = ["offline_access", "uma_authorization"]
}

# OpenID Client
resource "keycloak_openid_client" "client" {
  realm_id                     = keycloak_realm.realm.id
  client_id                    = var.app_name  # Use app_name for consistency with realm
  name                         = "${var.app_name} Client"
  enabled                      = true
  access_type                  = "PUBLIC"
  standard_flow_enabled        = true
  direct_access_grants_enabled = true
  # Allow redirect URIs from localhost and host.docker.internal (for local development)
  # In production, replace with specific frontend URLs
  valid_redirect_uris          = [
    "http://localhost:${var.frontend_port}/*",
    "http://localhost:${var.frontend_port}",
    "http://host.docker.internal:${var.frontend_port}/*",
    "http://host.docker.internal:${var.frontend_port}",
    "*"  # Fallback for development - remove in production
  ]
  web_origins                  = ["*"]
}

# IMPORTANT: Protocol mapper to expose realm roles as flat "role" claim
# This is required for NPL party automation to work correctly
resource "keycloak_openid_user_realm_role_protocol_mapper" "role_mapper" {
  realm_id  = keycloak_realm.realm.id
  client_id = keycloak_openid_client.client.id
  name      = "role"

  claim_name          = "role"
  multivalued         = true
  add_to_id_token     = true
  add_to_access_token = true
  add_to_userinfo     = true
}
```

### Generate Roles from NPL Parties

For each party found in NPL protocols, generate:

```hcl
# Role for 'bank' (from pBank)
resource "keycloak_role" "bank_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "bank"
  description = "Bank role - can manage products and services"
}

# User for 'bank' role
resource "keycloak_user" "bank" {
  realm_id   = keycloak_realm.realm.id
  username   = "bank@noumena.cloud"
  email      = "bank@noumena.cloud"
  first_name = "Bank"
  last_name  = "User"

  attributes = {
    "role" = jsonencode(["bank"])
    "organization" = jsonencode(["Your Organization"])
    "department" = jsonencode(["Banking Operations"])
  }

  initial_password {
    value     = var.default_password
    temporary = false
  }
}

# Assign role to user
resource "keycloak_user_roles" "bank" {
  realm_id = keycloak_realm.realm.id
  user_id  = keycloak_user.bank.id
  role_ids = [
    keycloak_role.bank_role.id
  ]
}
```

## Step 3: Automated Role Generation Script

Create a script to generate Terraform configuration from NPL protocols:

**File:** `scripts/generate-keycloak-roles.js`

```javascript
const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

// Extract parties from NPL files
function extractParties(nplDir) {
  const parties = new Set();
  const files = execSync(`find ${nplDir} -name "*.npl"`, { encoding: 'utf-8' })
    .trim()
    .split('\n');

  files.forEach(file => {
    const content = fs.readFileSync(file, 'utf-8');
    const protocolMatches = content.matchAll(/protocol\[([^\]]+)\]/g);
    
    for (const match of protocolMatches) {
      const partyList = match[1];
      const partyNames = partyList.split(',').map(p => p.trim());
      partyNames.forEach(party => {
        // Remove 'p' prefix if present
        const roleName = party.startsWith('p') ? party.substring(1) : party;
        // Convert to camelCase for role name
        const normalizedRole = roleName.charAt(0).toLowerCase() + roleName.slice(1);
        parties.add(normalizedRole);
      });
    }
  });

  return Array.from(parties);
}

// Generate Terraform role resources
function generateRoleTerraform(roleName) {
  const roleDisplayName = roleName.charAt(0).toUpperCase() + roleName.slice(1);
  const userName = roleName;
  const userEmail = `${roleName}@noumena.cloud`;
  
  return `
# --- ${roleDisplayName} role, user, and associations

resource "keycloak_role" "${roleName}_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "${roleName}"
  description = "${roleDisplayName} role - generated from NPL protocol parties"
}

resource "keycloak_user" "${roleName}" {
  realm_id   = keycloak_realm.realm.id
  depends_on = [keycloak_realm_user_profile.userprofile]
  username   = "${userEmail}"
  email      = "${userEmail}"
  first_name = "${roleDisplayName}"
  last_name  = "User"

  attributes = {
    "role" = jsonencode(["${roleName}"])
    "organization" = jsonencode(["Your Organization"])
    "department" = jsonencode(["${roleDisplayName} Operations"])
  }

  initial_password {
    value     = var.default_password
    temporary = false
  }
}

resource "keycloak_user_roles" "${roleName}" {
  realm_id = keycloak_realm.realm.id
  user_id  = keycloak_user.${roleName}.id
  role_ids = [
    keycloak_role.${roleName}_role.id
  ]
}
`;
}

// Main generation
function generateKeycloakProvisioning() {
  const nplDir = process.argv[2] || 'npl/src/main/npl-1.0';
  const outputFile = process.argv[3] || 'keycloak-provisioning/generated-roles.tf';
  
  console.log(`Scanning NPL files in: ${nplDir}`);
  const parties = extractParties(nplDir);
  
  console.log(`Found parties: ${parties.join(', ')}`);
  
  let terraformContent = `# Auto-generated Keycloak roles from NPL protocols
# Generated on: ${new Date().toISOString()}
# DO NOT EDIT MANUALLY - Regenerate using: node scripts/generate-keycloak-roles.js

`;

  parties.forEach(party => {
    terraformContent += generateRoleTerraform(party);
  });

  fs.writeFileSync(outputFile, terraformContent);
  console.log(`Generated Terraform configuration: ${outputFile}`);
}

generateKeycloakProvisioning();
```

## Step 4: Integration with Terraform

**File:** `keycloak-provisioning/terraform.tf`

Include the generated roles:

```hcl
# Base configuration (from Step 2)
# ...

# Include generated roles
# This file is auto-generated - do not edit manually
# Regenerate using: node scripts/generate-keycloak-roles.js
# source = "generated-roles.tf"
```

Or use Terraform modules:

```hcl
module "npl_roles" {
  source = "./modules/npl-roles"
  
  realm_id = keycloak_realm.realm.id
  default_password = var.default_password
  
  # Roles extracted from NPL
  roles = [
    "bank",
    "client",
    "relationshipManager"
  ]
}
```

## Step 5: Context-Based Role Descriptions

Use the original NPL generation context to create better role descriptions:

**Example Context:**
```
Create a dog training app with 3 roles (admin, trainer, guest) to manage, 
explain and track the progress of commands that a dog has learned.
```

**Generated Role Descriptions:**

```hcl
resource "keycloak_role" "admin_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "admin"
  description = "Administrator role - full access to manage dog training programs and system configuration"
}

resource "keycloak_role" "trainer_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "trainer"
  description = "Trainer role - can manage training sessions, track dog progress, and update command status"
}

resource "keycloak_role" "guest_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "guest"
  description = "Guest role - can view dog training information and progress reports"
}
```

## Step 6: Service Account Roles

For service parties (like `pFMP`, `pExConvert`), create service accounts:

```hcl
# Service role (from pFMP)
resource "keycloak_role" "fmp_role" {
  realm_id    = keycloak_realm.realm.id
  name        = "fmp"
  description = "FMP service account - provides market data"
}

resource "keycloak_user" "fmp" {
  realm_id   = keycloak_realm.realm.id
  username   = "fmp@noumena.cloud"
  email      = "fmp@noumena.cloud"
  first_name = "FMP"
  last_name  = "Service"

  attributes = {
    "organization" = jsonencode(["FMP Service"])
  }

  initial_password {
    value     = var.default_password
    temporary = false
  }
}

resource "keycloak_user_roles" "fmp" {
  realm_id = keycloak_realm.realm.id
  user_id  = keycloak_user.fmp.id
  role_ids = [
    keycloak_role.fmp_role.id
  ]
}
```

## Step 7: Keycloak Provisioning Dockerfile

**File:** `keycloak-provisioning/Dockerfile`

```dockerfile
FROM hashicorp/terraform:latest

# Install curl for health checks (not included in base image)
RUN apk add --no-cache curl

WORKDIR /terraform
COPY providers.tf terraform.tf generated-roles.tf /terraform/
COPY *.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/*.sh
VOLUME /state

RUN terraform init
ENTRYPOINT []
CMD ["/usr/local/bin/local.sh"]
```

> ⚠️ **Important:** The base Terraform image doesn't include `curl`, which is needed for health checks in `local.sh`.

**File:** `keycloak-provisioning/local.sh`

```bash
#!/bin/sh
set -e

echo "Waiting for Keycloak to be ready..."
KEYCLOAK_URL="${KEYCLOAK_URL:-http://keycloak:11000}"
max_attempts=90
attempt=0

while [ $attempt -lt $max_attempts ]; do
    if curl -sf "${KEYCLOAK_URL}/health/ready" > /dev/null 2>&1; then
        echo "Keycloak is ready!"
        break
    fi
    # Fallback: try master realm endpoint
    if curl -sf "${KEYCLOAK_URL}/realms/master" > /dev/null 2>&1; then
        echo "Keycloak is ready (master realm)!"
        break
    fi
    attempt=$((attempt + 1))
    echo "Attempt $attempt/$max_attempts - Keycloak not ready yet..."
    sleep 2
done

if [ $attempt -eq $max_attempts ]; then
    echo "ERROR: Keycloak did not become ready in time"
    exit 1
fi

# CRITICAL: Disable SSL for master realm (required for admin console access in dev)
echo "Disabling SSL requirement for master realm..."
TOKEN_RESPONSE=$(curl -s -X POST "${KEYCLOAK_URL}/realms/master/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=${KEYCLOAK_USER:-admin}" \
  -d "password=${KEYCLOAK_PASSWORD:-admin}" \
  -d "grant_type=password" \
  -d "client_id=admin-cli")

ACCESS_TOKEN=$(echo "$TOKEN_RESPONSE" | sed 's/.*"access_token":"\([^"]*\)".*/\1/')

if [ -n "$ACCESS_TOKEN" ] && [ "$ACCESS_TOKEN" != "$TOKEN_RESPONSE" ]; then
  curl -s -X PUT "${KEYCLOAK_URL}/admin/realms/master" \
    -H "Authorization: Bearer ${ACCESS_TOKEN}" \
    -H "Content-Type: application/json" \
    -d '{"sslRequired": "none"}'
  echo "Master realm SSL requirement disabled."
else
  echo "Warning: Could not get admin token to disable SSL for master realm"
fi

# Set TF vars from environment
export TF_VAR_keycloak_admin_username="${KEYCLOAK_USER:-admin}"
export TF_VAR_keycloak_admin_password="${KEYCLOAK_PASSWORD:-admin}"
export TF_VAR_keycloak_url="${KEYCLOAK_URL}"

cd /terraform
terraform init -upgrade
terraform apply -auto-approve -state=/state/state.tfstate

echo "Keycloak Provisioning Complete!"
```

> ⚠️ **Password Policy:** The default password policy is `length(6)` for development. Change to `length(8)` or stronger for production.

## Step 8: Providers Configuration

**File:** `keycloak-provisioning/providers.tf`

```hcl
terraform {
  required_providers {
    keycloak = {
      source  = "mrparkers/keycloak"
      version = "~> 4.1.0"
    }
  }
}

provider "keycloak" {
  client_id     = "admin-cli"
  username  = var.keycloak_admin_username
  password  = var.keycloak_admin_password
  url       = var.keycloak_url
  # Note: tls_insecure is not supported by the provider - use HTTP for local dev
}
```

## Step 9: Generation Workflow

1. **Generate roles from NPL:**
   ```bash
   node scripts/generate-keycloak-roles.js npl/src/main/npl-1.0 keycloak-provisioning/generated-roles.tf
   ```

2. **Review generated roles:**
   - Check `keycloak-provisioning/generated-roles.tf`
   - Verify all parties are included
   - Adjust descriptions if needed

3. **Build provisioning image:**
   ```bash
   docker compose build keycloak-provisioning
   ```

4. **Run provisioning:**
   ```bash
   docker compose up keycloak-provisioning
   ```

## Step 10: Role Mapping Examples

### Example 1: Simple App

**NPL Protocols:**
```npl
protocol[pAdmin, pTrainer, pGuest] DogTraining(...)
protocol[pAdmin, pTrainer] TrainingSession(...)
```

**Generated Roles:**
- `admin` - Full access
- `trainer` - Can manage training
- `guest` - Read-only access

### Example 2: Financial App

**NPL Protocols:**
```npl
protocol[pBank, pClient] Account(...)
protocol[pBank, pRelationshipManager] Product(...)
protocol[pBank, pClient, pRelationshipManager] Offer(...)
```

**Generated Roles:**
- `bank` - Bank operations
- `client` - Client access
- `relationshipManager` - Relationship management

## Best Practices

1. **Review generated roles** before provisioning
2. **Add role descriptions** based on context
3. **Create additional users** for testing
4. **Document role permissions** in README
5. **Regenerate** when NPL protocols change

## Troubleshooting

### Roles not appearing
- Check Terraform apply logs
- Verify Keycloak is healthy
- Check role names match frontend expectations

### Users can't login
- Verify default password is set
- Check user email format
- Verify realm name matches

### Missing roles
- Regenerate roles from NPL
- Check NPL protocol syntax
- Verify party extraction logic

## Next Steps

Once Keycloak provisioning is set up:
- Test login with generated users
- Verify roles in Keycloak admin console
- Update frontend role checks if needed
- Document role permissions

Then proceed to:
- [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md) - Set up frontend project

## Summary

This approach ensures:
- ✅ Roles automatically match NPL protocol parties
- ✅ Users are created for each role
- ✅ Consistent naming between NPL and Keycloak
- ✅ Easy regeneration when protocols change
- ✅ Context-aware role descriptions

