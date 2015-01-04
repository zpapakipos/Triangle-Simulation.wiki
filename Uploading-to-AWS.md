To upload files to an instance of EC2 on Amazon's AWS:

1. Go to http://aws.amazon.com/ and log into the console.
2. Click on "EC2", then on "Instances."
3. Click on the instance in question, then on "Connect."
4. In terminal, cd to the directory that contains the EC2 certificate and the file to be uploaded (in this case, cd ~/Desktop).
5. Use scp to copy the file to the instance using the syntax: scp -i ZoeEC2.pem creativity-project.html  ec2-user@54.69.89.11:/var/www/html/.