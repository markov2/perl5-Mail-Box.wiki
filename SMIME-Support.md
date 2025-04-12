# S/MIME

From [RFC8551](https://www.rfc-editor.org/info/rfc8551):
S/MIME provides a consistent way to send and receive secure MIME data.  Digital signatures provide authentication, message integrity, and non-repudiation with proof of origin. Encryption provides data confidentiality.  Compression can be used to reduce data size.

# Sources

The main spec.  S/MIME says to be fully backwards compatible, so older specs can be ignored
  * [RFC8551](https://www.rfc-editor.org/info/rfc8551): Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Message Specification
  * [RFC8550](https://www.rfc-editor.org/info/rfc8550): Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Certificate Handling

There are many RFCs which specify additional compression and signing algorithms:
  * [RFC8755](https://www.rfc-editor.org/info/rfc8755): Using Commercial National Security Algorithm Suite Algorithms in Secure/Multipurpose Internet Mail Extensions

Other related RFCs:
  * [RFC9216](https://www.rfc-editor.org/info/rfc9216): S/MIME Example Keys and Certificates