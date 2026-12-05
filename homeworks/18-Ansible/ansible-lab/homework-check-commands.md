Zadanie 1

ansible-playbook -i ~/ansible-lab/inventory_hardening.ini ~/ansible-lab/hardening.yml --check --diff -K
ansible-playbook -i ~/ansible-lab/inventory_hardening.ini ~/ansible-lab/hardening.yml -K
ansible-playbook -i ~/ansible-lab/inventory_hardening.ini ~/ansible-lab/hardening.yml -K


Zadanie 2

ansible-playbook site.yml --limit dev
ansible-playbook site.yml --limit prod

cat output/dev-web1.conf
cat output/prod-web1.conf


Zadanie 3

ansible-playbook raport-floty.yml

cat raport-floty.md



Inne przydatne komendy:

ansible-inventory --graph
ansible-inventory --host dev-web1
ansible-playbook ~/ansible-lab/site.yml --syntax-check
ansible-playbook raport-floty.yml --syntax-check
