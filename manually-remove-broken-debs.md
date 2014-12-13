If `dpkg --force-all -r package` does not work, then:

    mv /var/lib/dpkg/info/PACKAGE_NAME.* /tmp/
    dpkg --force-all -r package
