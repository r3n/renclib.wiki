# Email

You can enable email by the following sequence

    import <smtp>
    import <pop3>
    do <send>

# Identity

The current identity is stored in system/user/identity and takes the form of an object!

    == make object! [
      [self: email smtp pop3 esmtp-user esmtp-pass fqdn]
      [
        email: me@somewhere.net.nz
        smtp: "smtp.clear.net.nz"
        pop3: "pop.clear.net.nz"
        esmtp-user: "me"
        esmtp-pass: "password"
        fqdn: "clear.net.nz"
      ]
    ]

The fqdn stands for _fully qualified domain name_ and is required by some email services such as gmail before you can send email.  You can also use your current IPV4 address from services such as http://www.ip-adress.eu/ and either use the IPV4 address, or the reverse DNS value below that.

These values are used by __send__ eg. 

    send andreas@gmail.com "where are you?" 

though are not necessary if you use smtp directly instead of using __send__.

Other identities are stored in system/user/identities eg.

    system/user/identities: [ 	
        gmail [me@gmail.com "smtp.gmail.com:465" "pop.gmail.com:995" "me" "gmail-application-password" "clear.net.nz"] 
        clear [me@somewhere.net.nz "smtp.clear.net.nz" "pop.clear.net.n" "me" "password" "clear.net.nz"]
    ]

So, to switch identities to my gmail profile, it's as simple as

    set-net select system/user/identities 'gmail

These values can be setup in %rebol.r until %user.r is enabled.