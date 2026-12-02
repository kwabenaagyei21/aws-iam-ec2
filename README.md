# AWS IAM & EC2

A static HTML and CSS site for Module 02 of the Codomax AWS Cloud & DevOps internship. Open `index.html` locally to preview the site. Keep `styles.css` in the same folder.

## IAM and least privilege

An IAM user is an individual identity. An IAM group bundles permissions for IAM users. A role is an identity that trusted principals can assume to receive temporary credentials. A policy defines permissions, including what actions are allowed or denied on which resources. Least privilege means granting only the permissions needed for a task.

Use your authorized lab identity for the console steps. Apache serves local files and makes no AWS API calls, so this lab needs no IAM role attached to the EC2 instance. Keep your private SSH key out of GitHub.

## Launch the EC2 instance

1. In the EC2 console, choose **Launch instances**. Name it `module-02-web-server` and select **Amazon Linux 2023**. Choose a small instance allowed by your lab or AWS plan and review the estimated costs before launch. Compute, storage, and public IPv4 can incur charges.
2. Select or create an SSH key pair. If you create one, save the downloaded PEM file somewhere private, outside the website folder.
3. In **Network settings**, choose a public subnet whose route table has an internet gateway route, enable **Auto-assign public IP**, and create a security group with these IPv4 inbound rules:

   | Type | Port | Source |
   | --- | --- | --- |
   | SSH | TCP 22 | My IP (your public IPv4 address with /32) |
   | HTTP | TCP 80 | Anywhere-IPv4 (0.0.0.0/0) |

4. Launch the instance. After the status checks pass, copy its **Public IPv4 address** from the instance details.

## Install Apache and deploy

Use a local terminal with SSH. On a Chromebook, use the Linux Terminal if enabled, and make the PEM and website files available to Linux. Run the following from the folder containing `index.html` and `styles.css`. Replace the key path and the example IP in all commands.

```sh
chmod 400 ~/module-02.pem
scp -i ~/module-02.pem index.html styles.css ec2-user@203.0.113.10:~/
ssh -i ~/module-02.pem ec2-user@203.0.113.10
```

Then run these commands **on the EC2 instance**:

```sh
sudo dnf install -y httpd
sudo install -m 644 index.html styles.css /var/www/html/
sudo systemctl enable --now httpd
curl -fI http://localhost/
```

From your Chromebook, open `http://YOUR_PUBLIC_IPV4/`. Enter the `http://` prefix explicitly. Verify the page heading and styling load, then copy that exact address for the live website field. If SSH times out, check the security group’s source against your current public IP. If the page times out, check the public IP, subnet route, HTTP rule, and Apache status.

## Submit

- **GitHub Repo** — Create a repository such as `aws-iam-ec2`. Upload `index.html`, `styles.css`, and this `README.md` to the root. Copy the repository’s page URL.
- **Live Website** — Use the EC2 address you tested from your browser.
- **LinkedIn Post** — After deployment, post a screenshot of your site or describe what you configured. Tag Codomax Digital Solutions and copy the published post URL.

Keep the instance running while it needs to be reachable for review. Once the live URL is no longer needed, follow your lab's cleanup instructions. The public IP may change after a stop and start.

## AWS references

- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Create an EC2 security group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-security-group.html)
- [Connect using an SSH client](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- [Install Apache on Amazon Linux 2023](https://docs.aws.amazon.com/linux/al2023/ug/ec2-lamp-amazon-linux-2023.html)
- [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/)
