# Programa

Organizador de Arquivos em python por tipo

``` python

import os
import shutil

PASTA_ALVO = "Downloads"

if not os.path.exists(PASTA_ALVO):
    os.makedirs(PASTA_ALVO)
    open(os.path.join(PASTA_ALVO, 'foto_ferias.jpg'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'relatorio.pdf'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'logo.png'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'boleto.pdf'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'setup.exe'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'planilha.xlsx'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'musica.mp3'), 'w').close()
    open(os.path.join(PASTA_ALVO, 'video.mp4'), 'w').close()

PASTAS_DESTINO = {
    'Imagens': ['.jpg', '.png', '.gif', '.jpeg'],
    'Documentos': ['.pdf', '.docx', '.txt', '.xlsx'],
    'Midias': ['.mp3', '.mp4', '.avi', '.mkv'],
    'Programas': ['.exe', '.msi', '.deb', '.rpm']
}

PASTA_OUTROS = os.path.join(PASTA_ALVO, 'Outros')

print("Organizando arquivos da pasta Downloads...")
print("=" * 40)

for nome_arquivo in os.listdir(PASTA_ALVO):
    caminho_arquivo = os.path.join(PASTA_ALVO, nome_arquivo)
    
    if os.path.isdir(caminho_arquivo):
        continue
    
    _, extensao = os.path.splitext(nome_arquivo)
    movido = False
    
    for pasta, extensoes in PASTAS_DESTINO.items():
        if extensao.lower() in extensoes:
            caminho_destino = os.path.join(PASTA_ALVO, pasta)
            os.makedirs(caminho_destino, exist_ok=True)
            shutil.move(caminho_arquivo, caminho_destino)
            print(f"Movendo '{nome_arquivo}' para a pasta '{pasta}'.")
            movido = True
            break    
    if not movido:
        os.makedirs(PASTA_OUTROS, exist_ok=True)
        shutil.move(caminho_arquivo, PASTA_OUTROS)
        print(f"Movendo '{nome_arquivo}' para a pasta 'Outros'.")

print("=" * 40)
print("Organização concluída!")

# Mostra estatísticas finais
for pasta in ['Imagens', 'Documentos', 'Midias', 'Programas', 'Outros']:
    caminho_pasta = os.path.join(PASTA_ALVO, pasta)
    if os.path.exists(caminho_pasta):
        qtd_arquivos = len(os.listdir(caminho_pasta))
        print(f"{pasta}: {qtd_arquivos} arquivo(s)")

