# Google-Infra

🚀 𝐏𝐫𝐨𝐯𝐢𝐬𝐢𝐨𝐧 𝐆𝐂𝐏 𝐈𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞 𝐮𝐬𝐢𝐧𝐠 𝐓𝐞𝐫𝐫𝐚𝐟𝐨𝐫𝐦 𝐚𝐧𝐝 𝐉𝐞𝐧𝐤𝐢𝐧𝐬 | 𝐅𝐮𝐥𝐥 𝐂𝐈/𝐂𝐃 𝐏𝐢𝐩𝐞𝐥𝐢𝐧𝐞 𝐒𝐞𝐭𝐮𝐩 🌎

In this video, I demonstrate how to 𝐩𝐫𝐨𝐯𝐢𝐬𝐢𝐨𝐧 𝐆𝐨𝐨𝐠𝐥𝐞 𝐂𝐥𝐨𝐮𝐝 𝐏𝐥𝐚𝐭𝐟𝐨𝐫𝐦 (𝐆𝐂𝐏) 𝐢𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞 using 𝐓𝐞𝐫𝐫𝐚𝐟𝐨𝐫𝐦 𝐚𝐧𝐝 𝐉𝐞𝐧𝐤𝐢𝐧𝐬. We'll go step by step:

✅ 𝐂𝐫𝐞𝐚𝐭𝐢𝐧𝐠 𝐚 𝐕𝐢𝐫𝐭𝐮𝐚𝐥 𝐌𝐚𝐜𝐡𝐢𝐧𝐞 (𝐕𝐌) 𝐨𝐧 𝐆𝐂𝐏
✅ 𝐈𝐧𝐬𝐭𝐚𝐥𝐥𝐢𝐧𝐠 𝐉𝐞𝐧𝐤𝐢𝐧𝐬 𝐚𝐧𝐝 𝐓𝐞𝐫𝐫𝐚𝐟𝐨𝐫𝐦 𝐨𝐧 𝐭𝐡𝐞 𝐕𝐌
✅ 𝐆𝐞𝐧𝐞𝐫𝐚𝐭𝐢𝐧𝐠 𝐆𝐂𝐏 𝐈𝐀𝐌 𝐒𝐞𝐫𝐯𝐢𝐜𝐞 𝐀𝐜𝐜𝐨𝐮𝐧𝐭 𝐉𝐒𝐎𝐍 𝐜𝐫𝐞𝐝𝐞𝐧𝐭𝐢𝐚𝐥𝐬
✅ 𝐂𝐨𝐧𝐟𝐢𝐠𝐮𝐫𝐢𝐧𝐠 𝐉𝐞𝐧𝐤𝐢𝐧𝐬 𝐜𝐫𝐞𝐝𝐞𝐧𝐭𝐢𝐚𝐥𝐬 𝐰𝐢𝐭𝐡 𝐚 𝐬𝐞𝐜𝐫𝐞𝐭 𝐟𝐢𝐥𝐞
✅ 𝐒𝐭𝐨𝐫𝐢𝐧𝐠 𝐓𝐞𝐫𝐫𝐚𝐟𝐨𝐫𝐦 𝐬𝐜𝐫𝐢𝐩𝐭𝐬 𝐨𝐧 𝐚 𝐆𝐢𝐭𝐇𝐮𝐛 𝐫𝐞𝐩𝐨𝐬𝐢𝐭𝐨𝐫𝐲
✅ 𝐖𝐫𝐢𝐭𝐢𝐧𝐠 𝐚 𝐉𝐞𝐧𝐤𝐢𝐧𝐬 𝐩𝐢𝐩𝐞𝐥𝐢𝐧𝐞 𝐭𝐨 𝐚𝐮𝐭𝐨𝐦𝐚𝐭𝐞 𝐢𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞 𝐝𝐞𝐩𝐥𝐨𝐲𝐦𝐞𝐧𝐭
✅ 𝐔𝐬𝐢𝐧𝐠 𝐉𝐞𝐧𝐤𝐢𝐧𝐬 𝐜𝐡𝐨𝐢𝐜𝐞 𝐩𝐚𝐫𝐚𝐦𝐞𝐭𝐞𝐫𝐬 𝐭𝐨 𝐚𝐩𝐩𝐥𝐲 & 𝐝𝐞𝐬𝐭𝐫𝐨𝐲 𝐢𝐧𝐟𝐫𝐚𝐬𝐭𝐫𝐮𝐜𝐭𝐮𝐫𝐞


**1. Create VM on GCP & Install Jenkins & terraform and Install Plugins on Jenkins:**

**1.1. Install Terraform from official documentation:**

```
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```

- Install these plugins on jenkins: **terraform, blueocean, pipeline stage view**

- In **Jenkins Tools** Provide **Terraform Path**:

- On VM first hit this command:  ```which terraform```

**2. Create ```GCP IAM Service Account Credentails``` & Provide on ```GCP Credentails``` as (secret file)**

**2.1. Also ```Provide GCP Account ID``` on ```Jenkins Credentails``` as (secret text)**

**3. Create a Jenkins Pipeline**

```
pipeline {
    agent any
    environment {
        GOOGLE_APPLICATION_CREDENTIALS = credentials('gcp-service-account')
    }
    parameters {
        choice(name: 'ACTION', choices: ['apply', 'destroy'], description: 'Choose action: apply to create resources, destroy to delete them')
    }
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/a-kumar693/-google-cloud-prject-with-terraform-and-jenkins.git'
            }
        }
        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }
        stage('Terraform Plan') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                sh 'terraform plan'
            }
        }
        stage('Terraform Apply') {
            when { expression { params.ACTION == 'apply' } }
            steps {
                sh 'terraform apply --auto-approve'
            }
        }
        stage('Terraform Destroy') {
            when { expression { params.ACTION == 'destroy' } }
            steps {
                sh 'terraform destroy --auto-approve'
            }
        }
    }
}

```

**1. Adds a Jenkins parameter (ACTION)**

- Default options: ```apply``` (to create resources) and ```destroy``` (to delete them).

**2. Terraform Apply**

- Runs only if ACTION == ```apply```.

**3. Terraform Destroy**

- Runs only if ACTION == ```destroy```.

# How to Use It

**1️⃣ Running Apply (Provision Resources)**

- In Jenkins, **run the pipeline normally**, selecting ```apply``` in the dropdown.
- This will **create/update** infrastructure.

**2️⃣ Running Destroy (Delete Resources)**

- In Jenkins, **manually trigger the build** and select ```destroy```.
- Terraform will **remove all provisioned resources**.
