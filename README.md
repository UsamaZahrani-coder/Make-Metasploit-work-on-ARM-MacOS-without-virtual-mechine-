# Make Metasploit work on ARM MacOS

you need to install **brew** before going with the next steps

```jsx
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

now that you have installed brew do the next steps 

---

1.install Rosetta 2 to make x86_64 tanslates to the ARM CPUs

```jsx
softwareupdate --install-rosetta --agree-to-license
```

2.install Metasploit:

```jsx
brew install --cask metasploit
```

3.need to install nasm

```jsx
brew install nasm
```

4.we need to modify .zshrc file

```jsx
nano ~/.zshrc
```

5.add at the bottom Metasploit aliases 

```jsx
msfrun() {
    /opt/metasploit-framework/embedded/bin/ruby "$@"
}

# Exploit Development Tools
alias msf-pattern_create="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/pattern_create.rb"
alias msf-pattern_offset="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/pattern_offset.rb"
alias msf-nasm_shell="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/nasm_shell.rb"
alias msf-egghunter="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/egghunter.rb"
alias msf-metasm_shell="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/metasm_shell.rb"

# Payload Tools
alias msf-make_pdf="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/make_pdf_embedded.rb"
alias msf-virustotal="msfrun /opt/metasploit-framework/embedded/framework/tools/exploit/virustotal.rb"
```

now you can use the Metasploit in ARM MacOs natively without any VM