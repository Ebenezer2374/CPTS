Clarifying what the request is actually asking for.
Encoding/Decoding: Study Notes
Why it matters

When you modify and send custom HTTP requests, you often have to encode or decode data so the server handles it properly. Burp and ZAP both have built-in encoders, so you don’t need external tools.
URL encoding

Request data must be URL-encoded and headers set correctly, or the server may return an error. Key characters to encode:

    Space: may signal the end of the request data
    &: read as a parameter delimiter
    #: read as a fragment identifier

Burp (Repeater):

    Select the text, then right-click > Convert Selection > URL > URL-encode key characters, or press CTRL+U.
    You can also enable URL-encoding as you type.

ZAP: automatically URL-encodes request data in the background.

Other types exist, such as full URL-encoding and Unicode URL encoding, which help when a request has many special characters.
Other encodings

Web apps often encode their data, so you need to decode it to read the original. Servers may also expect a specific encoding, so you may need to encode your input. Both tools support:

    HTML
    Unicode
    Base64
    ASCII hex

Where to find them:
Burp	ZAP
Decoder tab	Encoder/Decoder/Hash (CTRL+E)
Inspector in Proxy and Repeater (recent versions)	Decode tab auto-tries various decoders
Worked example: Base64 cookie

Cookie found:

eyJ1c2VybmFtZSI6Imd1ZXN0IiwgImlzX2FkbWluIjpmYWxzZX0=

    Burp: paste it into Decoder, then Decode as > Base64.
    ZAP: paste it into Encoder/Decoder/Hash.

Decoded value:
json

{"username":"guest", "is_admin":false}

Tampering with the value

    Change guest to admin and false to true.
    Re-encode it with its original method (Base64).
    Use the new string in your request in Burp Repeater or the ZAP Request Editor.

json

{"username":"admin", "is_admin":true}

This tests whether the server trusts client-side data for privileges.
Tips

    Burp Decoder: select a new method in the output pane to encode or decode the result again.
    ZAP: copy the output and paste it into the input field to chain another step.
    ZAP custom tabs: use Add New Tab in Encoder/Decoder/Hash to build your own set of encoders and decoders.

Key takeaways

    URL-encode spaces, & and #, or the server may error.
    Burp: CTRL+U to URL-encode. ZAP does it automatically.
    Decode, edit, then re-encode with the original method to test tampered values.
    Encoded cookies can hide logic like is_admin, so they’re worth testing.

Question 1
The string found in the attached file has been encoded several times with various encoders. Try to use the decoding tools we discussed to decode it and get the flag.
HTB{3nc0d1n6_n1nj4}