# 🔐 Ubuntu Password Reset via GRUB (Advanced Recovery Mode)

This guide explains how to **reset a forgotten Ubuntu password** using the **GRUB console** and **root recovery shell**.  
It’s especially useful when you’ve lost access to your user account and need to regain administrative control.

---

## 🧭 Steps

### 1. Enter the GRUB Menu  

![GRUB menu 1](https://i0.wp.com/www.omgubuntu.co.uk/wp-content/uploads/2012/09/grub2-in-ubuntu.jpg?resize=700%2C454)
![GRUB menu 2](https://i.sstatic.net/cSDxK.png)
![GRUB menu 3](https://upload.wikimedia.org/wikipedia/commons/1/12/GRUB_screenshot.png)

1. **Hold** the <kbd>Shift</kbd> key **while booting** your computer.  
2. The **GRUB bootloader menu** will appear.  
3. Once visible, **press <kbd>c</kbd>** to open the GRUB command console.

---

### 2. Identify the Correct Partition  

![GRUB ls command](https://szymonkrajewski.pl/how-to-boot-system-from-usb-using-grub/grub_ls.jpg)
![GRUB listing partitions](https://us1.discourse-cdn.com/fedoraproject/original/3X/6/b/6b285f36e4edbb951f031c8218ddaa8f7faba9f5.jpeg)

Run:
```bash
ls
```
Then test each partition until you find the one with `/root`, `/etc`, `/home`:
```bash
ls (hd0,gpt2)/
```
If you see those directories, you found your root partition.

---

### 3. Set Root and Prefix, Then Load Normal Mode  

![GRUB console setup](https://miro.medium.com/0%2A5SuUGxJWc29x9kS5.png)
![insmod normal](https://media.geeksforgeeks.org/wp-content/uploads/20191104192254/3127.png)

Run:
```bash
set root=(hd0,gpt2)
set prefix=(hd0,gpt2)/boot/grub
insmod normal
normal
```
You should now see the GRUB boot menu again.

---

### 4. Boot into Recovery Mode  

![Ubuntu recovery 1](https://image-archive.developerhub.io/image/upload/v2_5059/stxuhcjr6jhj0kapkr5e/1623345589.png)
![Ubuntu recovery 2](https://static0.xdaimages.com/wordpress/wp-content/uploads/wm/2023/12/01e8n-1-1-1.png?dpr=1&fit=crop&q=70&w=634)

1. Select **Advanced options for Ubuntu**.  
2. Choose the entry ending with **(recovery mode)**.  
3. In the recovery menu, select **Drop to root shell prompt**.

---

### 5. Remount the Root Filesystem as Read/Write  

![Root shell prompt](https://linuxhandbook.com/content/images/size/w960/2023/02/remount-root-filesystem-linux.png)

Run:
```bash
mount -o remount,rw /
```

---

### 6. Reset the User Password  

![Change password command](https://i.stack.imgur.com/DkZmB.png)

Replace `your_username` with your real username:
```bash
passwd your_username
```
Enter a new password when prompted.

---

### 7. Reboot the System  

![Ubuntu reboot](https://i.stack.imgur.com/9hr34.png)

Finally, reboot:
```bash
reboot
```

Your system will now boot normally, and you can log in with your new password.

---

## 🧠 Notes
- To list users: `ls /home`
- Ensure **Caps Lock** is off when typing the new password.
- Works on most **Ubuntu/Debian-based** systems.

---

## 🧾 Disclaimer
This tutorial is intended **only for legitimate system recovery** on machines you own or administer.  
Do **not** use these instructions to access systems without explicit permission.
