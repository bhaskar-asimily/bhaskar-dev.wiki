# CE comparison run 3/27/2022
screen -S ce-run-bk-03272022
Crtl-A d
screen -x ce-run-bk-03272022
grep site /opt/asimily/automation/ansible/site_setup/hosts/cloud_hosts_ce
grep _tag /opt/asimily/automation/ansible/site_setup/hosts/cloud_hosts_ce
cat /opt/asimily/automation/ansible/site_setup/ymls/ce_cmprsn_role.yml
grep MAIN_DIR /opt/asimily/automation/ansible/site_setup/genric_runner.sh
grep sites_active /opt/asimily/automation/ansible/site_setup/genric_runner.sh
cd /opt/asimily/automation/ansible/site_setup/

**Start CE-Comparison Run**
bash genric_runner.sh -a 1 -x ce_cmprsn_role.yml

 1966  cd /opt/asimily/automation/ansible/site_setup/hosts
 1968  vim cloud_hosts_ce
 1969  cd /opt/asimily/automation/ansible/site_setup/run_ce/vars
 1975  cat main.yml
 1976  cp main.yml  /tmp/main.yml.bkbak
 1978  cd ..
 1980  cd vars/
 1982  cd /opt/asimily/automation/ansible/site_setup/ymls
 1984  vim ce_cmprsn_role.yml
 1995  screen -ls ce
 1996  screen -x 6089.ce-run-bk-03272022
 1997  screen -ls ce
 1998  screen -x 6111.ce-run-bk-03272022


### **Commands:**
 screen -x ce-c

 vim cloud_hosts_ce
  cd ../ymls/
 ls -lrt
  vim ce_cmprsn_role.yml
 cd ../run_ce/vars/
  vim main.yml
 cd ../../
 vim hosts/cloud_hosts_ce
 bash genric_runner.sh -a 1 -x ce_cmprsn_role.yml
  ls
 screen -x ce
 screen -x ce-c
 bash genric_runner.sh -a 1 -x ce_cmprsn_role.yml
 exit
  cd /opt/asimily/automation/ansible/site_setup/hosts

 vim cloud_hosts_ce
 cd /opt/asimily/automation/ansible/site_setup/run_ce/vars

  vim main.yml

  cat main.yml
  cp main.yml  /tmp/main.yml.bkbak
 
  cd ..
 
 cd vars/

 cd /opt/asimily/automation/ansible/site_setup/ymls

  vim ce_cmprsn_role.yml
 

# Main Instructions Satrt Here:

Vim Connect to the deployment server:
ssh foo@10.16.1.3


Check Tagging:
Check if tagging is done in (https://github.com/AsimilyInc/networkAnalytics/tags)


cloud_hosts_ce:
root@deployment-server-1:/opt/asimily/automation/ansible/site_setup/hosts# vim cloud_hosts_ce
Change the cloud_hosts_ce 
no_of_days=1
feature_tag=Rel-2021.08.15.1 (if tagging is not done use prod here) 
base_tag=Rel-2021.08.15


Check the activator: main.yml
Change the activator and queries to be executed:
root@deployment-server-1:/opt/asimily/automation/ansible/site_setup/run_ce/vars# vim main.yml


Uncomment required code:ce_cmprsn_role.yml
root@deployment-server-1:/opt/asimily/automation/ansible/site_setup/ymls# vim ce_cmprsn_role.yml
On yml file uncomment the lines
   - { role: git_setup, tags: [ 'ce_comprsn', 'site_setup', 'git_setup' ] }
    - { role: clean_up, tags: [ 'ce_comprsn', 'site_setup', 'clean_up' ] }
    - { role: create_structure, tags: [ 'ce_comprsn', 'site_setup', 'create_structure' ] }
    - { role: git_ce_cmprsn, tags: [ 'ce_comprsn', 'site_setup' ] }
    - { role: load_db, tags: [ 'ce_comprsn', 'site_setup', 'load_db' ] }
    - { role: db_upgrade , tags: [ 'ce_comprn', 'site_setup', 'pre_build' ], when: "base_update_db_flag and  '-base' in ansible_facts.hostname"}
    - { role: db_upgrade , tags: [ 'ce_comprn', 'site_setup', 'pre_build' ], when: "feature_update_db_flag and  '-feature' in ansible_facts.hostname"}
    - { role: build_local , tags: [ 'ce_comprn', 'site_setup', 'build_local' ]}
    - { role: run_ce ,  tags: [ 'ce_comprn', 'site_setup', 'run_ce' ]}

Check generic_runner.sh
vim genric_runner.sh
declare -a sites_active=("ce-comparison")
HOSTS="$MAIN_DIR/hosts/cloud_hosts_ce"

bash genric_runner.sh -a 1 -x ce_cmprsn_role.yml


Verification queries:

On base and feature VMs:
select device_family, count(*) from asset_list_view group by device_family order by device_family;
select device_state, count(*) from device_info group by device_state order by device_state;


On Base or feature VM:

On base: COPY (select * from raw_cloud.asset_list_view) to '/tmp/alv_baseline.csv' WITH (FORMAT CSV, HEADER);
SFTP to feature server; above file 
scp alv_baseline.csv foo@10.16.8.102:/tmp

On Feature -- create table tmp_alv_baseline as (select * from asset_list_view where 1=2);
On Feature -- COPY tmp_alv_baseline from '/tmp/alv_baseline.csv' delimiter ',' header csv;  (SFTP from 2 )
\copy (select distinct on (t0.id) t0.id, t0.mac, t1.ip, t0.device_type as baseline_device_type, t1.device_type as test_device_type, t0.device_model as baseline_device_model, t1.device_model as test_device_model, t0.manufacturer as baseline_mfg, t1.manufacturer as test_mfg, t0.os as baseline_os, t1.os as test_os, t0.os as baseline_os_version, t1.os as test_os_version, t0.device_state as baseline_device_state, t1.device_state as test_device_state from tmp_alv_baseline t0, asset_list_view t1 where t0.id = t1.id and (t0.device_type <> t1.device_type or t0.manufacturer <> t1.manufacturer or t0.device_model <> t1.device_model or t0.os <> t1.os or t0.os_version <> t1.os_version or t0.device_state <> t1.device_state))TO '/tmp/inova_baseline_result.csv' CSV HEADER;


\copy (select distinct on (t0.id) t0.id, t0.mac, t1.ip, t0.device_type as baseline_device_type, t1.device_type as test_device_type, t0.device_model as baseline_device_model, t1.device_model as test_device_model, t0.manufacturer as baseline_mfg, t1.manufacturer as test_mfg, t0.os as baseline_os, t1.os as test_os, t0.os_version as baseline_os_version, t1.os_version as test_os_version, t0.device_state as baseline_device_state, t1.device_state as test_device_state,  t0.hostname as baseline_hostname,  t1.hostname as test_hostname from tmp_alv_baseline t0, asset_list_view t1 where t0.id = t1.id and (t0.device_type <> t1.device_type or t0.manufacturer <> t1.manufacturer or t0.device_model <> t1.device_model or t0.os <> t1.os or t0.os_version <> t1.os_version or t0.device_state <> t1.device_state or t0.hostname <> t1.hostname))TO '/tmp/inova_baseline_result.csv' CSV HEADER;
scp /tmp/inova_baseline_result.csv pranalin@34.94.136.156:/tmp



Reference:
https://github.com/AsimilyInc/automation/wiki/CE-Comparison

https://docs.google.com/document/d/1G290_0wTuFKPF325kduppCPnRd9q9keasXDXlJZWnYk/edit#