 Название продукта взято из научно-фантастической литературы: в романах американской писательницы _Урсулы Ле Гуин_ была такая штука, 
 как  **Ansible** — это устройство для оперативной космической связи.

Источник:

https://hamsterden.ru/ansible-install-setup/

https://hamsterden.ru/ansible-playbooks/#vvedenie 

https://ansible-for-network-engineers.readthedocs.io/ru/latest/book/07_playbooks/handlers.html

https://docs.ansible.com/ansible/latest/cli/ansible-playbook.htm


Примерный скрипт,автоматом копирует на хост с ansible и запускает на выполнения, для NotePad++ NppExec плагина:
````
echo > Setup required Environment
echo -------------------------------------
ENV_SET PATH=D:\archivat\PuTTY
echo -------------------------------------
cd $(CURRENT_DIRECTORY)
echo > Saving Current File
echo -------------------------
npp_save
echo
echo > run program
echo -----------------------
cmd /c _copy_03-pb-yml.bat $(FULL_CURRENT_PATH)
echo
echo > Reset Environment
echo --------------------------
ENV_UNSET PATH
````
_copy_03-pb-yml.bat

````
@echo off

CHDIR /D D:\archivat\PuTTY 

echo cd /home/directory/ansible/ansible-playbooks/DMZ-TEST/ > 03-pb-yml.sftp
echo put %1 >> 03-pb-yml.sftp

psftp -i private.ppk -b D:\archivat\PuTTY\03-pb-yml.sftp -bc -be name_user@192.168.0.100

rem Убираем путь, оставляя только имя файла
for %%a in ("%1") do set "newvariable=%%~na"

echo cd /home/user_name/ansible > 03-pb-yml.ssh
rem echo ansible-playbook -i inventory --limit group_test_greeenplum ansible-playbooks/DMZ-TEST/%newvariable%.yml --syntax-check >> 03-pb-yml.ssh
echo ansible-playbook -i inventory --limit group_test_greeenplum ansible-playbooks/DMZ-TEST/%newvariable%.yml >> 03-pb-yml.ssh

plink -i private.ppk -batch name_user@192.168.0.100 -m 03-pb-yml.ssh

````
