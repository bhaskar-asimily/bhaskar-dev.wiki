
https://app.asana.com/0/1201757694732310/1200494699003468/f
Purge old device_X records for formerly virtual MAC devices manually and test with a few customer DBs


asimily=# drop table tmp_prev_virtual_mac_with_dynamic_ip;
DROP TABLE
asimily=# create table tmp_prev_virtual_mac_with_dynamic_ip as (select device_info_id as id, create_time from device_other where field_id in (select id from device_other_fields where field_name = 'virtual_mac') and field_value like '02:00:00%' and device_info_id in (select id from device_info where is_virtual_mac = false) and (device_info_id in (select device_info_id from device_ip where family(ip_addr) = 4 and is_local_ip = true group by device_info_id having count(*) > 1) or device_info_id in (select id from device_info where ip_addr is not null and ip_addr in (select ip_addr from device_ip where device_info_id in (select id from device_info where is_networking_device = false) group by ip_addr having count(*) > 1))) order by device_info_id);
SELECT 2239
asimily=# drop table tmp_purge_old_device_x_records;
DROP TABLE
asimily=# create table tmp_purge_old_device_x_records as (select di.id, t.create_time as real_mac_discovered_time from device_info di, tmp_prev_virtual_mac_with_dynamic_ip t, (select distinct on (device_info_id) device_info_id, last_updated_time from device_ip where device_info_id in (select id from tmp_prev_virtual_mac_with_dynamic_ip) order by device_info_id, last_updated_time desc) dip where t.id = di.id and t.id = dip.device_info_id and t.create_time > dip.last_updated_time - interval '12 months' order by t.create_time desc);
SELECT 796
asimily=# select device_type, count(*) from (:alv where id in (select id from tmp_purge_old_device_x_records)) a group by device_type having count(*) > 1 :obcd;
           device_type           | count
---------------------------------+-------
 IT Workstation                  |   317
 Infusion pump                   |   115
 Blood Glucose Monitoring System |    68
 Medical Device                  |    61
 Ultrasound                      |    40
 Smart Device                    |    31
 Mobile                          |    30
 Central Monitoring Station      |    19
 Imaging Workstation             |    14
 X-Ray Radiofluoroscopy          |    11
 Digital Radiography             |    11
 Medical Workstation             |    11
 Vital Signs Monitor             |    11
 Telesitter System               |    10
 IoT/Medical device              |     8
 Connectivity Hub                |     7
 Tablet/Speaker                  |     3
 Point-of-Sale Equipment         |     3
 Building Device                 |     3
 Patient Monitor                 |     3
 Mobile-Computer/Barcode-Scanner |     2
 Mobile/Tablet                   |     2
 Storage Device                  |     2
 Mobile/IoT device               |     2
(24 rows)

asimily=#
HN
Hithesh NamaToday at 12:32pm
Delete records from each device_x table using the delete query below:

delete from device_x where id in (select d.id from device_x d, tmp_purge_old_device_x_records t where d.device_info_id = t.id and d.last_updated_time < t.real_mac_discovered_time);

Below is list of device_x tables to be purged as of 3/31/1011:

device_application_info
device_astm
device_bacnet
device_call_station
device_capwap
device_cdp
device_central_monitor
device_data_flow
device_dcerpc
device_dhcp_info
device_dicom
device_dns
device_external_ip
device_ftp
device_hl7
device_http
device_http_host_name
device_http_request_target
device_ihe
device_ip
device_kerberos
device_ldap
device_llc
device_lldp
device_medical
device_mgcp
device_modbus
device_nbr
device_patient_monitor
device_patterns
device_phlp_monitor
device_port_info
device_printer
device_profinet
device_pulse_oximetry
device_quic
device_samsung_artik
device_script
device_sip
device_smb
device_snmp
device_ssdp
device_ssl_tls
device_syslog
device_tapa
device_telnet
device_vlan
device_wassp
device_welch_allyn
device_wlan
device_xml
HN
Hithesh Nama created this task.Jun 21, 2021
5 more comments
HN
Hithesh NamaToday at 12:30pm(edited)
Below are queries from Inova on 3/31/2022:

asimily=# drop table tmp_prev_virtual_mac_with_dynamic_ip;
DROP TABLE
asimily=# create table tmp_prev_virtual_mac_with_dynamic_ip as (select device_info_id as id, create_time from device_other where field_id in (select id from device_other_fields where… See More
HN
Hithesh NamaToday at 12:32pm
Delete records from each device_x table using the delete query below:

delete from device_x where id in (select d.id from device_x d, tmp_purge_old_device_x_records t where d.device_info_id = t.id and d.last_updated_time < t.real_mac_discovered_time);

Below is list of device_x tables to be purged as… See More