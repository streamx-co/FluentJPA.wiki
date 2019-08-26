After completing your purshase you will receive a mail similar to this:

![Order Confirmation](OrderConfirmation.PNG).

* Open your favorite editor and create a root resource named `fluent-jpa.lic`.
* Copy received license into that file:

![License File](licfile.PNG).

You are done! When running, FluentJPA will print a message like this:

```txt
##########################################################################

Thank you for using FluentJPA in the awesome 'My awesome project' project!
Your quota is 100 queries. License expires at 2020-Aug-27.

##########################################################################
```

* For flexibility, there is also an option to specify the license via API: `FluentJPA.checkLicense()`.
