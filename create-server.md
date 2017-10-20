to create server you should run:

```
$ ansible-playbook create_server.yml --extra-vars '{"sname": "<server_name>", \
                                                    "sflavor": "<server_flavor_id>", \
                                                    "keys": "<ssh_key_pair_id>", \
                                                    "sdomain": "<domain_id>", \
                                                    "spassword": "<otp2join_ipa>", \
                                                    "snet": "<subnet_id>", \
                                                    "security": ["security_group0_id", "security_group1_id", ...], \
                                                    "simage": "<source_image_id>", \
                                                    "vsize": "<size_in_gb>"}'
```