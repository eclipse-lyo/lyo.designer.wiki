**Q: All the boxes in the model have "Invalid" written inside.**

A: Downgrade to Eclipse 2018-09 or older (as of 2019-04-20).

**Q: I am getting javax.servlet.ServletException: org.glassfish.jersey.server.ContainerException: org.apache.jasper.JasperException: Unable to compile class for JSP**

A: You have re-generated the POJOs from the Specification model with Lyo Designer 4.0 but your OSLC Server code was generated with Lyo Designer 2.4 or lower.