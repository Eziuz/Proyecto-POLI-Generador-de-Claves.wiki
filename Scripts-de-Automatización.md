# 📜 Scripts de Automatización

Esta guía documenta los scripts de automatización utilizados en el proyecto POLI-Generador-de-Claves para facilitar los procesos de release, build y despliegue.

## 🎯 Visión General

Los scripts de automatización implementados permiten:

- 🏷️ **Gestionar** releases con versionado semántico
- 🔄 **Automatizar** tareas repetitivas
- 📦 **Estandarizar** procesos de build y despliegue
- 🛠️ **Simplificar** operaciones complejas


---

## 📋 Script de Release

El script `release.sh` automatiza la creación de releases con versionado semántico, facilitando la gestión de versiones del proyecto.

### Código Completo

```shellscript
#!/bin/bash

# Script para crear releases con versionado semántico
# Uso: ./scripts/release.sh [major|minor|patch] [mensaje]

set -e

# Colores
GREEN='\033[0;32m'
BLUE='\033[0;34m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
NC='\033[0m'

# Función de logging
log() {
    echo -e "${BLUE}[$(date +'%Y-%m-%d %H:%M:%S')]${NC} $1"
}

success() {
    echo -e "${GREEN}✅ $1${NC}"
}

warning() {
    echo -e "${YELLOW}⚠️  $1${NC}"
}

error() {
    echo -e "${RED}❌ $1${NC}"
    exit 1
}

# Verificar parámetros
BUMP_TYPE="${1:-patch}"
RELEASE_MESSAGE="${2:-Release version}"

if [[ ! "$BUMP_TYPE" =~ ^(major|minor|patch)$ ]]; then
    error "Tipo de bump inválido. Usa: major, minor, o patch"
fi

# Verificar que estamos en la rama main/master
CURRENT_BRANCH=$(git branch --show-current)
if [[ "$CURRENT_BRANCH" != "main" && "$CURRENT_BRANCH" != "master" ]]; then
    warning "No estás en la rama main/master. Rama actual: $CURRENT_BRANCH"
    read -p "¿Continuar? (y/N): " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        exit 1
    fi
fi

# Verificar que no hay cambios sin commitear
if [[ -n $(git status --porcelain) ]]; then
    error "Hay cambios sin commitear. Haz commit de todos los cambios antes de crear un release."
fi

# Obtener la versión actual
CURRENT_VERSION=$(node -p "require('./package.json').version")
log "Versión actual: $CURRENT_VERSION"

# Calcular nueva versión
IFS='.' read -ra VERSION_PARTS <<< "$CURRENT_VERSION"
MAJOR=${VERSION_PARTS[0]}
MINOR=${VERSION_PARTS[1]}
PATCH=${VERSION_PARTS[2]}

case $BUMP_TYPE in
    "major")
        MAJOR=$((MAJOR + 1))
        MINOR=0
        PATCH=0
        ;;
    "minor")
        MINOR=$((MINOR + 1))
        PATCH=0
        ;;
    "patch")
        PATCH=$((PATCH + 1))
        ;;
esac

NEW_VERSION="$MAJOR.$MINOR.$PATCH"
log "Nueva versión: $NEW_VERSION"

# Confirmar el release
echo
warning "¿Crear release $NEW_VERSION? (y/N): "
read -n 1 -r
echo
if [[ ! $REPLY =~ ^[Yy]$ ]]; then
    log "Release cancelado"
    exit 0
fi

# Actualizar package.json
log "Actualizando package.json..."
npm version "$NEW_VERSION" --no-git-tag-version

# Crear commit del release
log "Creando commit del release..."
git add package.json
git commit -m "chore: bump version to $NEW_VERSION"

# Crear tag
log "Creando tag v$NEW_VERSION..."
git tag -a "v$NEW_VERSION" -m "$RELEASE_MESSAGE $NEW_VERSION"

# Push cambios y tags
log "Pushing cambios y tags..."
git push origin "$CURRENT_BRANCH"
git push origin "v$NEW_VERSION"

success "Release $NEW_VERSION creado exitosamente!"
echo
log "Para triggear el build en Jenkins, haz push del tag:"
echo -e "${GREEN}git push origin v$NEW_VERSION${NC}"
echo
log "El pipeline detectará automáticamente el tag y creará la imagen con versión $NEW_VERSION"
```

### 🔍 Análisis del Script

#### Funciones de Utilidad

```shellscript
# Colores y funciones de logging
GREEN='\033[0;32m'
BLUE='\033[0;34m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
NC='\033[0m'

log() { echo -e "${BLUE}[$(date +'%Y-%m-%d %H:%M:%S')]${NC} $1"; }
success() { echo -e "${GREEN}✅ $1${NC}"; }
warning() { echo -e "${YELLOW}⚠️  $1${NC}"; }
error() { echo -e "${RED}❌ $1${NC}"; exit 1; }
```

| Función | Propósito | Uso
|-----|-----|-----
| `log()` | Mensajes informativos | Mostrar progreso
| `success()` | Mensajes de éxito | Confirmar operaciones completadas
| `warning()` | Advertencias | Alertar sobre posibles problemas
| `error()` | Errores fatales | Detener ejecución con mensaje


#### Validaciones Iniciales

```shellscript
# Verificar parámetros
BUMP_TYPE="${1:-patch}"
RELEASE_MESSAGE="${2:-Release version}"

if [[ ! "$BUMP_TYPE" =~ ^(major|minor|patch)$ ]]; then
    error "Tipo de bump inválido. Usa: major, minor, o patch"
fi

# Verificar rama y cambios pendientes
CURRENT_BRANCH=$(git branch --show-current)
if [[ "$CURRENT_BRANCH" != "main" && "$CURRENT_BRANCH" != "master" ]]; then
    warning "No estás en la rama main/master. Rama actual: $CURRENT_BRANCH"
    read -p "¿Continuar? (y/N): " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        exit 1
    fi
fi

if [[ -n $(git status --porcelain) ]]; then
    error "Hay cambios sin commitear. Haz commit de todos los cambios antes de crear un release."
fi
```

| Validación | Propósito | Acción
|-----|-----|-----
| Tipo de bump | Asegurar valor válido | Error si no es major/minor/patch
| Rama actual | Verificar rama correcta | Advertencia si no es main/master
| Cambios pendientes | Evitar commits parciales | Error si hay cambios sin commitear


#### Cálculo de Versión

```shellscript
# Obtener la versión actual
CURRENT_VERSION=$(node -p "require('./package.json').version")
log "Versión actual: $CURRENT_VERSION"

# Calcular nueva versión
IFS='.' read -ra VERSION_PARTS <<< "$CURRENT_VERSION"
MAJOR=${VERSION_PARTS[0]}
MINOR=${VERSION_PARTS[1]}
PATCH=${VERSION_PARTS[2]}

case $BUMP_TYPE in
    "major")
        MAJOR=$((MAJOR + 1))
        MINOR=0
        PATCH=0
        ;;
    "minor")
        MINOR=$((MINOR + 1))
        PATCH=0
        ;;
    "patch")
        PATCH=$((PATCH + 1))
        ;;
esac

NEW_VERSION="$MAJOR.$MINOR.$PATCH"
log "Nueva versión: $NEW_VERSION"
```

**Lógica de Versionado Semántico:**

```mermaid
Diagram.download-icon {
            cursor: pointer;
            transform-origin: center;
        }
        .download-icon .arrow-part {
            transition: transform 0.35s cubic-bezier(0.35, 0.2, 0.14, 0.95);
             transform-origin: center;
        }
        button:has(.download-icon):hover .download-icon .arrow-part, button:has(.download-icon):focus-visible .download-icon .arrow-part {
          transform: translateY(-1.5px);
        }
        #mermaid-diagram-rsdh{font-family:var(--font-geist-sans);font-size:12px;fill:#000000;}#mermaid-diagram-rsdh .error-icon{fill:#552222;}#mermaid-diagram-rsdh .error-text{fill:#552222;stroke:#552222;}#mermaid-diagram-rsdh .edge-thickness-normal{stroke-width:1px;}#mermaid-diagram-rsdh .edge-thickness-thick{stroke-width:3.5px;}#mermaid-diagram-rsdh .edge-pattern-solid{stroke-dasharray:0;}#mermaid-diagram-rsdh .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-diagram-rsdh .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-diagram-rsdh .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-diagram-rsdh .marker{fill:#666;stroke:#666;}#mermaid-diagram-rsdh .marker.cross{stroke:#666;}#mermaid-diagram-rsdh svg{font-family:var(--font-geist-sans);font-size:12px;}#mermaid-diagram-rsdh p{margin:0;}#mermaid-diagram-rsdh .label{font-family:var(--font-geist-sans);color:#000000;}#mermaid-diagram-rsdh .cluster-label text{fill:#333;}#mermaid-diagram-rsdh .cluster-label span{color:#333;}#mermaid-diagram-rsdh .cluster-label span p{background-color:transparent;}#mermaid-diagram-rsdh .label text,#mermaid-diagram-rsdh span{fill:#000000;color:#000000;}#mermaid-diagram-rsdh .node rect,#mermaid-diagram-rsdh .node circle,#mermaid-diagram-rsdh .node ellipse,#mermaid-diagram-rsdh .node polygon,#mermaid-diagram-rsdh .node path{fill:#eee;stroke:#999;stroke-width:1px;}#mermaid-diagram-rsdh .rough-node .label text,#mermaid-diagram-rsdh .node .label text{text-anchor:middle;}#mermaid-diagram-rsdh .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-diagram-rsdh .node .label{text-align:center;}#mermaid-diagram-rsdh .node.clickable{cursor:pointer;}#mermaid-diagram-rsdh .arrowheadPath{fill:#333333;}#mermaid-diagram-rsdh .edgePath .path{stroke:#666;stroke-width:2.0px;}#mermaid-diagram-rsdh .flowchart-link{stroke:#666;fill:none;}#mermaid-diagram-rsdh .edgeLabel{background-color:white;text-align:center;}#mermaid-diagram-rsdh .edgeLabel p{background-color:white;}#mermaid-diagram-rsdh .edgeLabel rect{opacity:0.5;background-color:white;fill:white;}#mermaid-diagram-rsdh .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-diagram-rsdh .cluster rect{fill:hsl(0, 0%, 98.9215686275%);stroke:#707070;stroke-width:1px;}#mermaid-diagram-rsdh .cluster text{fill:#333;}#mermaid-diagram-rsdh .cluster span{color:#333;}#mermaid-diagram-rsdh div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:var(--font-geist-sans);font-size:12px;background:hsl(-160, 0%, 93.3333333333%);border:1px solid #707070;border-radius:2px;pointer-events:none;z-index:100;}#mermaid-diagram-rsdh .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#000000;}#mermaid-diagram-rsdh .flowchart-link{stroke:hsl(var(--gray-400));stroke-width:1px;}#mermaid-diagram-rsdh .marker,#mermaid-diagram-rsdh marker,#mermaid-diagram-rsdh marker *{fill:hsl(var(--gray-400))!important;stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rsdh .label,#mermaid-diagram-rsdh text,#mermaid-diagram-rsdh text>tspan{fill:hsl(var(--black))!important;color:hsl(var(--black))!important;}#mermaid-diagram-rsdh .background,#mermaid-diagram-rsdh rect.relationshipLabelBox{fill:hsl(var(--white))!important;}#mermaid-diagram-rsdh .entityBox,#mermaid-diagram-rsdh .attributeBoxEven{fill:hsl(var(--gray-150))!important;}#mermaid-diagram-rsdh .attributeBoxOdd{fill:hsl(var(--white))!important;}#mermaid-diagram-rsdh .label-container,#mermaid-diagram-rsdh rect.actor{fill:hsl(var(--white))!important;stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rsdh line{stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rsdh :root{--mermaid-font-family:var(--font-geist-sans);}majorminorpatchLeer versión actualTipo de bump?Incrementar MAJOR, resetearMINOR y PATCHIncrementar MINOR, resetearPATCHIncrementar PATCHNueva versión
```

| Tipo | Ejemplo | Resultado | Uso
|-----|-----|-----
| **major** | 1.2.3 → 2.0.0 | Cambios incompatibles | Nuevas versiones importantes
| **minor** | 1.2.3 → 1.3.0 | Nuevas funcionalidades | Mejoras compatibles
| **patch** | 1.2.3 → 1.2.4 | Correcciones de bugs | Parches y fixes


#### Actualización y Commit

```shellscript
# Actualizar package.json
log "Actualizando package.json..."
npm version "$NEW_VERSION" --no-git-tag-version

# Crear commit del release
log "Creando commit del release..."
git add package.json
git commit -m "chore: bump version to $NEW_VERSION"

# Crear tag
log "Creando tag v$NEW_VERSION..."
git tag -a "v$NEW_VERSION" -m "$RELEASE_MESSAGE $NEW_VERSION"

# Push cambios y tags
log "Pushing cambios y tags..."
git push origin "$CURRENT_BRANCH"
git push origin "v$NEW_VERSION"
```

| Paso | Comando | Propósito
|-----|-----|-----
| Actualizar versión | `npm version` | Modificar package.json
| Crear commit | `git commit` | Registrar cambio de versión
| Crear tag | `git tag -a` | Marcar punto de release
| Push cambios | `git push` | Sincronizar con repositorio remoto
| Push tag | `git push origin v$NEW_VERSION` | Publicar tag para CI/CD


---

## 🚀 Uso del Script de Release

### Ejemplos de Uso

```shellscript
# Incrementar versión patch (1.2.3 → 1.2.4)
./scripts/release.sh patch "Fix bug in password generator"

# Incrementar versión minor (1.2.3 → 1.3.0)
./scripts/release.sh minor "Add new password strength meter"

# Incrementar versión major (1.2.3 → 2.0.0)
./scripts/release.sh major "Complete UI redesign"
```

### Flujo de Trabajo Recomendado

```mermaid
Diagram.download-icon {
            cursor: pointer;
            transform-origin: center;
        }
        .download-icon .arrow-part {
            transition: transform 0.35s cubic-bezier(0.35, 0.2, 0.14, 0.95);
             transform-origin: center;
        }
        button:has(.download-icon):hover .download-icon .arrow-part, button:has(.download-icon):focus-visible .download-icon .arrow-part {
          transform: translateY(-1.5px);
        }
        #mermaid-diagram-rshu{font-family:var(--font-geist-sans);font-size:12px;fill:#000000;}#mermaid-diagram-rshu .error-icon{fill:#552222;}#mermaid-diagram-rshu .error-text{fill:#552222;stroke:#552222;}#mermaid-diagram-rshu .edge-thickness-normal{stroke-width:1px;}#mermaid-diagram-rshu .edge-thickness-thick{stroke-width:3.5px;}#mermaid-diagram-rshu .edge-pattern-solid{stroke-dasharray:0;}#mermaid-diagram-rshu .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-diagram-rshu .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-diagram-rshu .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-diagram-rshu .marker{fill:#666;stroke:#666;}#mermaid-diagram-rshu .marker.cross{stroke:#666;}#mermaid-diagram-rshu svg{font-family:var(--font-geist-sans);font-size:12px;}#mermaid-diagram-rshu p{margin:0;}#mermaid-diagram-rshu .label{font-family:var(--font-geist-sans);color:#000000;}#mermaid-diagram-rshu .cluster-label text{fill:#333;}#mermaid-diagram-rshu .cluster-label span{color:#333;}#mermaid-diagram-rshu .cluster-label span p{background-color:transparent;}#mermaid-diagram-rshu .label text,#mermaid-diagram-rshu span{fill:#000000;color:#000000;}#mermaid-diagram-rshu .node rect,#mermaid-diagram-rshu .node circle,#mermaid-diagram-rshu .node ellipse,#mermaid-diagram-rshu .node polygon,#mermaid-diagram-rshu .node path{fill:#eee;stroke:#999;stroke-width:1px;}#mermaid-diagram-rshu .rough-node .label text,#mermaid-diagram-rshu .node .label text{text-anchor:middle;}#mermaid-diagram-rshu .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-diagram-rshu .node .label{text-align:center;}#mermaid-diagram-rshu .node.clickable{cursor:pointer;}#mermaid-diagram-rshu .arrowheadPath{fill:#333333;}#mermaid-diagram-rshu .edgePath .path{stroke:#666;stroke-width:2.0px;}#mermaid-diagram-rshu .flowchart-link{stroke:#666;fill:none;}#mermaid-diagram-rshu .edgeLabel{background-color:white;text-align:center;}#mermaid-diagram-rshu .edgeLabel p{background-color:white;}#mermaid-diagram-rshu .edgeLabel rect{opacity:0.5;background-color:white;fill:white;}#mermaid-diagram-rshu .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-diagram-rshu .cluster rect{fill:hsl(0, 0%, 98.9215686275%);stroke:#707070;stroke-width:1px;}#mermaid-diagram-rshu .cluster text{fill:#333;}#mermaid-diagram-rshu .cluster span{color:#333;}#mermaid-diagram-rshu div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:var(--font-geist-sans);font-size:12px;background:hsl(-160, 0%, 93.3333333333%);border:1px solid #707070;border-radius:2px;pointer-events:none;z-index:100;}#mermaid-diagram-rshu .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#000000;}#mermaid-diagram-rshu .flowchart-link{stroke:hsl(var(--gray-400));stroke-width:1px;}#mermaid-diagram-rshu .marker,#mermaid-diagram-rshu marker,#mermaid-diagram-rshu marker *{fill:hsl(var(--gray-400))!important;stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rshu .label,#mermaid-diagram-rshu text,#mermaid-diagram-rshu text>tspan{fill:hsl(var(--black))!important;color:hsl(var(--black))!important;}#mermaid-diagram-rshu .background,#mermaid-diagram-rshu rect.relationshipLabelBox{fill:hsl(var(--white))!important;}#mermaid-diagram-rshu .entityBox,#mermaid-diagram-rshu .attributeBoxEven{fill:hsl(var(--gray-150))!important;}#mermaid-diagram-rshu .attributeBoxOdd{fill:hsl(var(--white))!important;}#mermaid-diagram-rshu .label-container,#mermaid-diagram-rshu rect.actor{fill:hsl(var(--white))!important;stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rshu line{stroke:hsl(var(--gray-400))!important;}#mermaid-diagram-rshu :root{--mermaid-font-family:var(--font-geist-sans);}DesarrolloCommitsPull RequestMerge a main./scripts/release.shJenkins BuildDocker Image
```

### Integración con Jenkins

El script de release crea un tag Git que el pipeline de Jenkins detecta automáticamente:

1. **Ejecutar script**: `./scripts/release.sh minor "Nueva funcionalidad"`
2. **Tag creado**: `v1.2.0`
3. **Jenkins detecta** el tag en el stage "Determine Version"
4. **IS_RELEASE** se establece como `true`
5. **Imagen Docker** se etiqueta como `latest`


---

## 🔧 Personalización del Script

### Añadir Validaciones Adicionales

```shellscript
# Añadir después de las validaciones existentes
# Verificar que los tests pasan
log "Ejecutando tests..."
if ! npm test; then
    error "Los tests han fallado. No se puede crear el release."
fi
```

### Añadir Notificaciones

```shellscript
# Añadir al final del script
# Enviar notificación de Slack
if command -v curl &> /dev/null; then
    log "Enviando notificación..."
    curl -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"🚀 Release v$NEW_VERSION publicado!\"}" \
        $SLACK_WEBHOOK_URL
fi
```

### Automatizar Changelog

```shellscript
# Añadir antes de crear el commit
log "Generando changelog..."
PREV_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
if [[ -n "$PREV_TAG" ]]; then
    git log --pretty=format:"- %s" $PREV_TAG..HEAD > CHANGELOG.tmp
    echo -e "# Changelog para v$NEW_VERSION\n\n$(cat CHANGELOG.tmp)\n\n$(cat CHANGELOG.md)" > CHANGELOG.md
    rm CHANGELOG.tmp
    git add CHANGELOG.md
fi
```

---

## 📋 Otros Scripts Útiles

### 🧪 Script de Test Automatizado

```shellscript
#!/bin/bash
# test-docker.sh - Prueba la imagen Docker localmente

set -e

IMAGE_NAME="usuario/generador-claves"
TAG="${1:-latest}"

echo "🧪 Probando imagen $IMAGE_NAME:$TAG..."

# Detener contenedores previos
docker rm -f test-generador 2>/dev/null || true

# Ejecutar la imagen
echo "🚀 Iniciando contenedor..."
docker run -d --name test-generador -p 3000:3000 $IMAGE_NAME:$TAG

# Esperar a que inicie
echo "⏳ Esperando a que la aplicación inicie..."
sleep 5

# Verificar que responde
echo "🔍 Verificando respuesta HTTP..."
if curl -s http://localhost:3000 | grep -q "Generador"; then
    echo "✅ La aplicación responde correctamente"
    EXIT_CODE=0
else
    echo "❌ La aplicación no responde como se esperaba"
    EXIT_CODE=1
fi

# Limpiar
echo "🧹 Limpiando..."
docker rm -f test-generador

exit $EXIT_CODE
```

### 🔄 Script de Despliegue

```shellscript
#!/bin/bash
# deploy.sh - Despliega la aplicación en producción

set -e

VERSION="${1:-latest}"
CONTAINER_NAME="generador-claves-prod"

echo "🚀 Desplegando versión $VERSION..."

# Detener contenedor actual si existe
docker rm -f $CONTAINER_NAME 2>/dev/null || true

# Descargar última imagen
docker pull usuario/generador-claves:$VERSION

# Desplegar nuevo contenedor
docker run -d \
  --name $CONTAINER_NAME \
  -p 80:3000 \
  --restart unless-stopped \
  usuario/generador-claves:$VERSION

echo "✅ Despliegue completado. Aplicación disponible en http://localhost"
```

### 🔍 Script de Diagnóstico

```shellscript
#!/bin/bash
# diagnose.sh - Recopila información de diagnóstico

set -e

echo "🔍 Recopilando información de diagnóstico..."

# Información del sistema
echo "📊 Información del sistema:"
uname -a
docker --version
node --version

# Estado de contenedores
echo -e "\n🐳 Contenedores Docker:"
docker ps -a | grep generador-claves

# Logs recientes
echo -e "\n📜 Logs recientes:"
docker logs --tail 50 generador-claves-prod 2>&1

# Uso de recursos
echo -e "\n💻 Uso de recursos:"
docker stats --no-stream generador-claves-prod

echo "✅ Diagnóstico completado"
```

---

## 🚨 Troubleshooting

### Error: "Permission denied"

**Síntomas:**

```plaintext
-bash: ./scripts/release.sh: Permission denied
```

**Solución:**

```shellscript
# Añadir permisos de ejecución
chmod +x ./scripts/release.sh
```

### Error: "Cannot read version from package.json"

**Síntomas:**

```plaintext
Error: Cannot read version from package.json
```

**Solución:**

```shellscript
# Verificar que package.json existe y tiene el campo version
if [ ! -f package.json ]; then
    error "package.json no encontrado"
fi

# Verificar formato de package.json
if ! jq . package.json > /dev/null 2>&1; then
    error "package.json tiene formato inválido"
fi
```

### Error: "Failed to push refs"

**Síntomas:**

```plaintext
error: failed to push some refs to 'origin'
```

**Solución:**

```shellscript
# Actualizar repositorio antes de push
log "Actualizando repositorio..."
git pull --rebase origin "$CURRENT_BRANCH"
```

---

## 📚 Mejores Prácticas

### 1. 📝 Documentación Clara

- ✅ **Comentarios** explicativos en el código
- ✅ **Mensajes** informativos durante la ejecución
- ✅ **Instrucciones** de uso al final del script


### 2. 🛡️ Manejo de Errores

- ✅ `set -e` para detener en errores
- ✅ Validaciones de parámetros
- ✅ Mensajes de error descriptivos


### 3. 🔄 Idempotencia

- ✅ Scripts pueden ejecutarse múltiples veces sin efectos secundarios
- ✅ Verificación de estado antes de acciones
- ✅ Limpieza de recursos temporales


### 4. 👥 Interactividad

- ✅ Confirmación antes de acciones importantes
- ✅ Feedback visual con colores
- ✅ Logs claros del progreso


---

## 📚 Referencias y Recursos

### Documentación Oficial

- 📖 [Bash Scripting Guide](https://tldp.org/LDP/abs/html/)
- 🏷️ [Semantic Versioning](https://semver.org/)
- 🔄 [Git Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)


### Herramientas Útiles

- 🔍 [ShellCheck](https://www.shellcheck.net/) - Analizador de scripts
- 📝 [Explainshell](https://explainshell.com/) - Explicación de comandos
- 🧪 [Bats](https://github.com/bats-core/bats-core) - Testing para Bash