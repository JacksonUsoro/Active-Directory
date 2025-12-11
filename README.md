# Active-Directory

<h1> Homelab Cloud Active Directory Domain Services</h1>

<h2> Overview</h2>

<p>This project simulates a corporate IT environment entirely within a virtualized infrastructure. By leveraging VirtualBox, I built a fully functional Active Directory domain from the ground up—complete with a domain controller, automated user provisioning, and a client workstation joined to the domain. The goal was to gain hands-on experience with enterprise-level identity management, networking, and system administration.</p>

<h2>Architecture</h2>

<p>The lab environment consists of two virtual machines communicating over an internal network:</p>



| Component | Role | Operating System |
|-----------|------|------------------|
| Domain Controller | Hosts AD DS, DNS, DHCP | Windows Server 2019 |
| Client Workstation | Domain-joined endpoint | Windows 10 Pro |

<h2> Implementation Steps</h2>

<h3>1. Domain Controller Setup</h3>
<p>Deployed Windows Server 2019 as the backbone of the environment. Installed and configured <strong>Active Directory Domain Services (AD DS)</strong> to establish the domain <code>homelabdomain.com</code>. Configured <strong>DNS</strong> for name resolution within the domain and set up <strong>DHCP</strong> with custom scope rules to automatically assign IP addresses to devices joining the network.</p>

<h3>2. Automated User Provisioning with PowerShell</h3>
<p>Rather than manually creating user accounts, I wrote a PowerShell script to batch-create <strong>1,000+ mock users</strong> from a text file containing first and last names. The script automatically generates usernames (first initial + last name), creates an Organizational Unit, and provisions each account with a default password.</p>

<h4>PowerShell Script:</h4>

```powershell
# ----- Edit these Variables for your own Use Case ----- #
$PASSWORD_FOR_USERS   = "Password1"
$USER_FIRST_LAST_LIST = Get-Content .\names.txt
# ------------------------------------------------------ #

$password = ConvertTo-SecureString $PASSWORD_FOR_USERS -AsPlainText -Force
New-ADOrganizationalUnit -Name _USERS -ProtectedFromAccidentalDeletion $false

foreach ($n in $USER_FIRST_LAST_LIST) {
    $first = $n.Split(" ")[0].ToLower()
    $last = $n.Split(" ")[1].ToLower()
    $username = "$($first.Substring(0,1))$($last)".ToLower()
    Write-Host "Creating user: $($username)" -BackgroundColor Black -ForegroundColor Cyan

    New-AdUser -AccountPassword $password `
               -GivenName $first `
               -Surname $last `
               -DisplayName $username `
               -Name $username `
               -EmployeeID $username `
               -PasswordNeverExpires $true `
               -Path "ou=_USERS,$(([ADSI]`"").distinguishedName)" `
               -Enabled $true
}
```

<h3>3. Client Workstation Integration</h3>
<p>Spun up a second VM running Windows 10 Pro and joined it to <code>homelabdomain.com</code>. Successfully authenticated using one of the newly created mock user credentials. Verified network connectivity and DNS resolution by pinging <code>www.google.com</code> through the command line.</p>

<h2> Tools & Technologies</h2>

<img src="https://i.imgur.com/ropIRBI.jpeg" />
<img src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" />
<img src="https://img.shields.io/badge/Windows%20Server%202019-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Windows%2010%20Pro-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" />
<img src="https://img.shields.io/badge/Active%20Directory-0078D6?style=for-the-badge&logo=microsoft&logoColor=white" />

<h2> Key Takeaways</h2>

<ul>
  <li><strong>Active Directory Fundamentals:</strong> Gained practical experience with AD DS, OUs, user/group management, and domain architecture</li>
  <li><strong>PowerShell Automation:</strong> Learned to automate repetitive administrative tasks at scale</li>
  <li><strong>Network Services:</strong> Configured DHCP scopes and DNS for seamless domain communication</li>
  <li><strong>Enterprise Simulation:</strong> Understood how corporate environments manage identity and access</li>
</ul>

<h2> Acknowledgments</h2>

<p><strong>Reference & Instructor:</strong> <a href="https://www.youtube.com/@JoshMadakor">Josh Madakor</a></p>
