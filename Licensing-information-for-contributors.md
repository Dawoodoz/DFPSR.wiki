# Licensing information for contributors
The following is an explanation to how licensing will be done and is not a license on its own, so it does not require any formal language. This will instead be enforced by rejecting any pull-requests in violation of the project's license practices.

As I (David Piuva) interpret the ZLIB open source license, being non-revocable is implied by open source ethics, but not explicitly stated. The ideal solution would be to write a new license which both makes fraud more difficult and is non-revocable, but having it approved as open source for the many services would take time, so I use a combination of two terms (ZLIB and public domain) for different modules.

## Received contributions are public domain
To prevent anyone from **pulling back contributions** using a copyright claim, all significant contributions to this project not made by the main contributor (David Piuva) must be licensed as **public domain** using a separate license with your names. ([unlicense.org](https://unlicense.org)) Tiny contributions can have the name added below the copyright line in the ZLIB license, so that it's published by the main contributor (only for small patches and such, not whole algorithms).

Motivation:
* Users of the library are guaranteed that the library is **non-revocable**. Otherwise any contributor could use extortion or ban certain countries from using the library. Open source should be free for everyone.
* No responsibility as a publisher falls on the main contributor if you stole code from work. Licensing is independent for anything that's large enough to be stolen.
* The main contributor cannot claim exclusive ownership to public domain contributions. They are free to be re-used by anyone in other projects, just as if they were published separately and the library just happened to use it.

## The rest is permissive ZLIB open source
The majority of the code is however copyrighted under the permissive **ZLIB open source license**, which only requires that the copyright notice stays in source code distributions and nobody lies about who wrote the code. This would be difficult to enforce using the public domain license when not explicitly stated in the terms.

Motivation:
* The library has an ability to be legally represented for the sake of all its users. Without having any copyright claim at all, it would be difficult to punish scammers for lying about having made the library in order to sell it to unaware buyers. Most forms for copyright complaints still require a copyright owner in order to be filed, because the laws are written for big corporations.