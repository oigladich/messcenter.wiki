# Выполнить команды Создание нового ключа SSH
1. Открыть Git Bash.
2. Заменить на свой email под которым зарегистрирована учетная запись на github

`ssh-keygen -t ed25519 -C "your_email@example.com"`
3. В появившемся окне следовать инстуркциям

`
Generating public/private ed25519 key pair.
Enter file in which to save the key (/c/Users/User/.ssh/id_ed25519): ssh_your_email.pub
`

4. Ввести пароль (придумать) 
`
Enter passphrase for "ssh_your_email.pub" (empty for no passphrase)
`