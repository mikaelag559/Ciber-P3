# Lanzar la VM:
qemu-system-x86_64 -m 512 -smp 1 -hda weyland-vm.qcow2 -nic user,model=e1000,hostfwd=tcp::8080-:80

# HACER MEMORIA 

## Instalar software
sudo apt update
sudo apt install pandoc texlive-latex-base texlive-latex-recommended texlive-fonts-recommended
sudo apt-get install texlive-xetex

wget -c https://github.com/lierdakil/pandoc-crossref/releases/download/v0.3.10.0a/pandoc-crossref-Linux.tar.xz
tar -xf pandoc-crossref-Linux.tar.xz
sudo mv pandoc-crossref /usr/local/bin/
sudo chmod a+x /usr/local/bin/pandoc-crossref
sudo mkdir -p /usr/local/man/man1
sudo mv pandoc-crossref.1  /usr/local/man/man1

## Crear PDF

Si usas referencias cruzadas (![Texto](img.png){#fig:ejemplo}):
pandoc memoria.md -o memoria.pdf --filter pandoc-crossref --pdf-engine=xelatex

Si no:
pandoc memoria.md -o memoria.pdf --pdf-engine=xelatex