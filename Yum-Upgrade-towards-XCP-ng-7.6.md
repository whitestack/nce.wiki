If you are reading this page, this means that you want to upgrade an old XCP-ng (7.4 or 7.5), using `yum`, towards XCP-ng 7.6.

This should extremely rarely happen since there's XCP-ng 8.0 available (or more, depending on when you read this).

## How to upgrade from XCP-ng 7.4 or 7.5 towards XCP-ng 7.6

Let's start: open a terminal to your XCP-ng server, as root.

#### 1. Import the public key

Since XCP-ng 7.6, your system needs to know our public key to be able to verify the authenticity of repository metadata and RPMs. If your system's version is currently lower than 7.6, you need to import the key first:

* Follow the steps at [[How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#import-the-public-key]]
* Also copy the downloaded key to /etc/pki/rpm-gpg/RPM-GPG-KEY-xcpng, that's where yum will expect to find it
  ```
  cp RPM-GPG-KEY-xcpng /etc/pki/rpm-gpg/RPM-GPG-KEY-xcpng
  ```

Done? Good. You won't have to do it again.

#### 2. Download and verify the yum `.repo` file
We will download the repository file that will tell yum where to download the packages from, and we will verify its authenticity and its integrity.

* Define the target version:
  ```
  export VER=7.6
  ```
  
In the commands below your shell will automatically replace `$VER` with the value that you defined.

* Download the files
  ```
  wget https://updates.xcp-ng.org/7/xcp-ng-$VER.repo -O xcp-ng-$VER.repo
  wget https://updates.xcp-ng.org/7/SHA256SUMS -O SHA256SUMS
  wget https://updates.xcp-ng.org/7/SHA256SUMS.asc -O SHA256SUMS.asc
  ```
* Follow the steps at [[How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#check-a-repository-repo-file]]
* Install the verified repository file so that yum uses it.
  ```
  cp xcp-ng-$VER.repo /etc/yum.repos.d/xcp-ng.repo
  # help yum taking the change into account immediately
  yum clean metadata 
  ```

#### 3. Upgrade the system's packages
```
yum update
```

Note: you will have to accept the use of the GPG key we installed in step 1, several times. Say yes. Alternatively `yum update -y` will automatically answer 'yes' to all questions, but you'll miss a chance to check the list of upgraded packages before they are actually installed.

#### 4. Workaround an upgrade bug in XCP-ng 7.4.0 *(only if current installed version = 7.4.0)*
Skip this step if your current installed version is >= 7.4.1.
```
# workaround a bug in old xcp-featured
yum reinstall xcp-featured
```

#### 5. Reboot the host
**ALWAYS REBOOT THE POOL MASTER FIRST.**