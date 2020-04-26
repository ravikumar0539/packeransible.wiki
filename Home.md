First Execute the Terraform in path ( terraformcode/dev)

**terraform apply --var-file=dev.tfvar **

and then execute ansible file in path (terraformcode/dev/packer)
**ansible-playbook main.yml -v**