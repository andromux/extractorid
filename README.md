# 🎯 YouTube Channel ID Extractor Action

## Estructura del proyecto
```
youtube-channel-extractor/
├── action.yml
├── Dockerfile
├── main.py
├── requirements.txt
├── entrypoint.sh
├── README.md
└── .gitignore
```

## 1. action.yml
```yaml
name: 'YouTube Channel ID Extractor'
description: 'Extrae el Channel ID de una URL de YouTube y lo guarda en un archivo'
author: 'Tu Usuario'

inputs:
  youtube-url:
    description: 'URL del canal de YouTube (requerido)'
    required: true
  output-filename:
    description: 'Nombre del archivo de salida'
    required: false
    default: 'identificador.txt'
  commit-message:
    description: 'Mensaje del commit'
    required: false
    default: 'feat: add YouTube channel ID'
  author-name:
    description: 'Nombre del autor del commit'
    required: false
    default: 'github-actions[bot]'
  author-email:
    description: 'Email del autor del commit'
    required: false
    default: '41898282+github-actions[bot]@users.noreply.github.com'

outputs:
  channel-id:
    description: 'El Channel ID extraído'
  file-path:
    description: 'Ruta del archivo creado'
  extraction-method:
    description: 'Método usado para extraer el ID'
  channel-name:
    description: 'Nombre del canal (si se encuentra)'

runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.youtube-url }}
    - ${{ inputs.output-filename }}
    - ${{ inputs.commit-message }}
    - ${{ inputs.author-name }}
    - ${{ inputs.author-email }}

branding:
  icon: 'youtube'
  color: 'red'
```

## 2. Dockerfile
```dockerfile
FROM python:3.11-slim

# Instalar dependencias del sistema
RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Establecer directorio de trabajo
WORKDIR /github/workspace

# Copiar archivos de requisitos
COPY requirements.txt /app/

# Instalar dependencias de Python
RUN pip install --no-cache-dir -r /app/requirements.txt

# Copiar código fuente
COPY main.py /app/
COPY entrypoint.sh /app/

# Hacer ejecutable el script de entrada
RUN chmod +x /app/entrypoint.sh

# Establecer el punto de entrada
ENTRYPOINT ["/app/entrypoint.sh"]
```

## 3. requirements.txt
```txt
requests==2.31.0
beautifulsoup4==4.12.2
lxml==4.9.3
```

## 4. main.py
```python
#!/usr/bin/env python3
"""
YouTube Channel ID Extractor para GitHub Actions
Basado en tu script idSimple.py pero adaptado para GitHub Actions
"""

import os
import sys
import requests
from bs4 import BeautifulSoup
import re
from pathlib import Path
import json
from urllib.parse import urlparse

class GitHubActionsChannelExtractor:
    def __init__(self):
        self.session = requests.Session()
        # Headers para simular navegador real
        self.session.headers.update({
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
            'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
            'Accept-Language': 'en-US,en;q=0.5',
            'Accept-Encoding': 'gzip, deflate',
            'DNT': '1',
            'Connection': 'keep-alive',
            'Upgrade-Insecure-Requests': '1'
        })
    
    def normalize_url(self, url):
        """Normaliza la URL de YouTube"""
        if not url.startswith(('http://', 'https://')):
            url = 'https://' + url
        return url
    
    def get_channel_id(self, url):
        """Extrae el Channel ID de una URL de YouTube - Basado en tu código"""
        try:
            print(f"🔍 Obteniendo página: {url}")
            response = self.session.get(url, timeout=15)
            response.raise_for_status()

            # Parsear HTML
            soup = BeautifulSoup(response.text, 'html.parser')

            # Método 1: Buscar meta tag con itemprop="channelId"
            meta_tag = soup.find('meta', {'itemprop': 'channelId'})
            if meta_tag and meta_tag.get('content'):
                return meta_tag['content'], "meta tag itemprop"

            # Método 2: Buscar en link canonical
            canonical = soup.find('link', {'rel': 'canonical'})
            if canonical and canonical.get('href'):
                match = re.search(r'/channel/([a-zA-Z0-9_-]+)', canonical['href'])
                if match:
                    return match.group(1), "link canonical"

            # Método 3: Buscar en el código fuente con regex
            channel_id_patterns = [
                r'"channelId":"(UC[a-zA-Z0-9_-]{22})"',
                r'"ucid":"(UC[a-zA-Z0-9_-]{22})"',
                r'<meta itemprop="channelId" content="([^"]+)">'
            ]

            for pattern in channel_id_patterns:
                matches = re.findall(pattern, response.text)
                if matches:
                    return matches[0], "regex en código fuente"

            return None, "No se encontró el Channel ID"

        except requests.RequestException as e:
            return None, f"Error de conexión: {e}"
        except Exception as e:
            return None, f"Error: {e}"
    
    def extract_channel_info(self, soup):
        """Extrae información adicional del canal"""
        info = {}
        
        try:
            # Nombre del canal
            title_tag = soup.find('title')
            if title_tag:
                title = title_tag.text.strip()
                if title.endswith(' - YouTube'):
                    title = title[:-10]
                info['name'] = title
            
            # Meta descripción
            desc_tag = soup.find('meta', {'name': 'description'})
            if desc_tag and desc_tag.get('content'):
                info['description'] = desc_tag['content']
                
        except Exception as e:
            print(f"⚠️ Error extrayendo información adicional: {e}")
            
        return info
    
    def get_repo_info(self):
        """Obtiene información del repositorio desde variables de entorno"""
        github_repository = os.environ.get('GITHUB_REPOSITORY', '')
        if github_repository:
            return github_repository  # formato: owner/repo
        return "unknown/unknown"
    
    def set_github_output(self, name, value):
        """Establece output para GitHub Actions"""
        github_output = os.environ.get('GITHUB_OUTPUT')
        if github_output:
            with open(github_output, 'a') as f:
                f.write(f"{name}={value}\n")
        else:
            print(f"OUTPUT: {name}={value}")
    
    def create_output_file(self, channel_id, filename, repo_info, channel_info):
        """Crea el archivo de salida con el formato especificado"""
        
        # Crear contenido del archivo
        content = f"{repo_info}/{channel_id}\n"
        
        # Si hay información adicional, añadirla como comentarios
        if channel_info.get('name'):
            content += f"# Canal: {channel_info['name']}\n"
        
        content += f"# Extraído automáticamente por GitHub Actions\n"
        content += f"# URL original: {sys.argv[1]}\n"
        
        # Escribir archivo
        file_path = Path(filename)
        file_path.write_text(content, encoding='utf-8')
        
        print(f"✅ Archivo creado: {file_path}")
        print(f"📄 Contenido:")
        print(content)
        
        return str(file_path)

def main():
    if len(sys.argv) < 2:
        print("❌ Error: Se requiere la URL del canal como argumento")
        sys.exit(1)
    
    # Argumentos
    youtube_url = sys.argv[1]
    output_filename = sys.argv[2] if len(sys.argv) > 2 else 'identificador.txt'
    commit_message = sys.argv[3] if len(sys.argv) > 3 else 'feat: add YouTube channel ID'
    author_name = sys.argv[4] if len(sys.argv) > 4 else 'github-actions[bot]'
    author_email = sys.argv[5] if len(sys.argv) > 5 else '41898282+github-actions[bot]@users.noreply.github.com'
    
    print("🎯 YouTube Channel ID Extractor para GitHub Actions")
    print("=" * 55)
    print(f"📺 URL: {youtube_url}")
    print(f"📄 Archivo de salida: {output_filename}")
    
    # Crear extractor
    extractor = GitHubActionsChannelExtractor()
    
    # Normalizar URL
    normalized_url = extractor.normalize_url(youtube_url)
    
    # Extraer Channel ID
    channel_id, method = extractor.get_channel_id(normalized_url)
    
    if not channel_id:
        print(f"❌ {method}")
        extractor.set_github_output('channel-id', '')
        extractor.set_github_output('extraction-method', method)
        sys.exit(1)
    
    print(f"✅ Channel ID encontrado: {channel_id}")
    print(f"🔧 Método utilizado: {method}")
    
    # Obtener información del repositorio
    repo_info = extractor.get_repo_info()
    print(f"📁 Repositorio: {repo_info}")
    
    # Extraer información adicional del canal
    try:
        response = extractor.session.get(normalized_url, timeout=15)
        soup = BeautifulSoup(response.text, 'html.parser')
        channel_info = extractor.extract_channel_info(soup)
    except:
        channel_info = {}
    
    # Crear archivo de salida
    file_path = extractor.create_output_file(
        channel_id, 
        output_filename, 
        repo_info, 
        channel_info
    )
    
    # Establecer outputs para GitHub Actions
    extractor.set_github_output('channel-id', channel_id)
    extractor.set_github_output('file-path', file_path)
    extractor.set_github_output('extraction-method', method)
    extractor.set_github_output('channel-name', channel_info.get('name', ''))
    
    # Configurar git para el commit
    os.system(f'git config --global user.name "{author_name}"')
    os.system(f'git config --global user.email "{author_email}"')
    
    # Añadir archivo al git
    os.system(f'git add "{output_filename}"')
    
    # Verificar si hay cambios para commitear
    result = os.system('git diff --staged --quiet')
    if result != 0:  # Si hay cambios
        os.system(f'git commit -m "{commit_message}"')
        print(f"✅ Commit creado: {commit_message}")
    else:
        print("ℹ️ No hay cambios para commitear")
    
    print("🎉 Proceso completado exitosamente!")

if __name__ == "__main__":
    main()
```

## 5. entrypoint.sh
```bash
#!/bin/bash
set -e

echo "🚀 Iniciando YouTube Channel ID Extractor..."
echo "📋 Argumentos recibidos:"
echo "  URL: $1"
echo "  Archivo: $2"
echo "  Mensaje: $3"
echo "  Autor: $4"
echo "  Email: $5"

# Ejecutar el script principal
python /app/main.py "$@"

echo "✅ Extracción completada"
```

## 6. README.md
```markdown
# YouTube Channel ID Extractor Action

Esta GitHub Action extrae automáticamente el Channel ID de una URL de YouTube y lo guarda en un archivo con el formato `usuario/repo/channel_id`.

## 🚀 Uso

```yaml
name: Extraer Channel ID
on:
  workflow_dispatch:
    inputs:
      youtube_url:
        description: 'URL del canal de YouTube'
        required: true
        type: string

jobs:
  extract:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        
      - name: Extraer Channel ID
        id: extract
        uses: tuusuario/youtube-channel-extractor@v1
        with:
          youtube-url: ${{ github.event.inputs.youtube_url }}
          output-filename: 'mi-canal-id.txt'
          
      - name: Mostrar resultados
        run: |
          echo "Channel ID: ${{ steps.extract.outputs.channel-id }}"
          echo "Archivo creado: ${{ steps.extract.outputs.file-path }}"
          echo "Método: ${{ steps.extract.outputs.extraction-method }}"
          echo "Nombre del canal: ${{ steps.extract.outputs.channel-name }}"
```

## 📋 Inputs

| Input | Descripción | Requerido | Default |
|-------|-------------|-----------|---------|
| `youtube-url` | URL del canal de YouTube | ✅ | - |
| `output-filename` | Nombre del archivo de salida | ❌ | `identificador.txt` |
| `commit-message` | Mensaje del commit | ❌ | `feat: add YouTube channel ID` |
| `author-name` | Nombre del autor | ❌ | `github-actions[bot]` |
| `author-email` | Email del autor | ❌ | `41898282+github-actions[bot]@users.noreply.github.com` |

## 📤 Outputs

| Output | Descripción |
|--------|-------------|
| `channel-id` | El Channel ID extraído |
| `file-path` | Ruta del archivo creado |
| `extraction-method` | Método usado para la extracción |
| `channel-name` | Nombre del canal |

## 📁 Formato del archivo

El archivo generado tendrá este formato:
```
usuario/repo/UCxxxxxxxxxxxxxxxxxx
# Canal: Nombre del Canal
# Extraído automáticamente por GitHub Actions
# URL original: https://youtube.com/@canal
```
```

## 7. .gitignore
```gitignore
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```
