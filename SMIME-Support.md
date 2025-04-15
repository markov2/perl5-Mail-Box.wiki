# S/MIME

From [RFC8551](https://www.rfc-editor.org/info/rfc8551):
S/MIME provides a consistent way to send and receive secure MIME data.  Digital signatures provide authentication, message integrity, and non-repudiation with proof of origin. Encryption provides data confidentiality.  Compression can be used to reduce data size.

# Sources

The main spec.  S/MIME says to be fully backwards compatible, so older specs can be ignored
  * [RFC8551](https://www.rfc-editor.org/info/rfc8551): Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Message Specification
  * [RFC8550](https://www.rfc-editor.org/info/rfc8550): Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Certificate Handling

There are many RFCs which specify additional compression and signing algorithms:
  * [RFC8755](https://www.rfc-editor.org/info/rfc8755): Using Commercial National Security Algorithm Suite Algorithms in Secure/Multipurpose Internet Mail Extensions
  * [RFC7114](https://www.rfc-editor.org/info/rfc7114): Creation of a Registry for smime-type Parameter Values (IANA)
  * [RFC7107](https://www.rfc-editor.org/info/rfc7107): Object Identifier Registry for the S/MIME Mail Security Working Group
  * [RFC6664](https://www.rfc-editor.org/info/rfc6664): S/MIME Capabilities for Public Key Definitions
  * [RFC5754](https://www.rfc-editor.org/info/rfc5754): Using SHA2 Algorithms with Cryptographic Message Syntax
  * [RFC5114](https://www.rfc-editor.org/info/rfc5114): Additional Diffie-Hellman Groups for Use with IETF Standards
  * [RFC4490](https://www.rfc-editor.org/info/rfc4490): Using the GOST 28147-89, GOST R 34.11-94, GOST R 34.10-94, and GOST R 34.10-2001 Algorithms with Cryptographic Message Syntax (CMS)
  * [RFC4262](https://www.rfc-editor.org/info/rfc4262): X.509 Certificate Extension for Secure/Multipurpose Internet Mail Extensions (S/MIME) Capabilities

Other related RFCs:
  * [RFC9216](https://www.rfc-editor.org/info/rfc9216): S/MIME Example Keys and Certificates
  * [RFC8162](https://www.rfc-editor.org/info/rfc8162): (Experimental) Using Secure DNS to Associate Certificates with Domain Names for S/MIME
  * [RFC7912](https://www.rfc-editor.org/info/rfc7912): Message Authorizing Email Header Field and Its Use for the Draft and Release Procedure (<tt>MMHS-Authorizing-Users</tt> header)
  * [RFC7508](https://www.rfc-editor.org/info/rfc7508): (Experimental) Securing Header Fields with S/MIME
  * [RFC7281](https://www.rfc-editor.org/info/rfc7281): Authentication-Results Registration for S/MIME Signature Verification
  * [RFC4134](https://www.rfc-editor.org/info/rfc4134): Examples of S/MIME Messages

# Support in Perl

The best way to implement S/MIME in MailBox would be to integrate an existing S/MIME implementation for Perl into the infra.  Or, to learn from these existing implementations.

At the moment (April 2025) CPAN lists
  * [Crypt::SMIME](https://metacpan.org/dist/Crypt-SMIME/view/SMIME.pod)
  * [Crypt::Simple::SMIME](https://metacpan.org/pod/Crypt::Simple::SMIME)
  * [Crypt::OpenSSL::SMIME](https://metacpan.org/pod/Crypt::OpenSSL::SMIME)
  * [OpenCA::OpenSSL](https://metacpan.org/release/MADWOLF/OpenCA-OpenSSL-2.0.29/view/OpenSSL.pm) module OpenSSL::SMIME
  * [Mail::Milter::Authentication::Handler::SMIME](https://metacpan.org/pod/Mail::Milter::Authentication::Handler::SMIME)
  * [Crypt:SMimeEngine](https://metacpan.org/pod/Crypt::SMimeEngine)

The Milter filter seems to demonstrate how to use Crypt::SMIME in read code.