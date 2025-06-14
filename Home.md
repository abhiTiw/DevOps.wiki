Terraform Commands

az login --use-device-code
This will give you a code and a link to open in your browser manually.
az login --allow-no-subscriptions
This will:
•	Force a new token (ignoring the expired one),
•	Still let you log in even if you don’t have a subscription assigned (useful for free/guest accounts).

az account list --output table
Check for active subscription

az login --tenant <TENANT_ID>
Log in to a Specific Tenant	


Cloud Native: 
Terraform plan –var ‘rg-name=Abhi-rg01’ –var ‘rg-location=westus’









