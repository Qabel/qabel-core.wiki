# Secure Coding Guideline

If you plan to write code that directly uses crypto routines or even
plan to write your own crypto functionality, then you really MUST carefully
read the following notes.


## Timing Awareness

The execution time of a program routine can be a critical information when
it comes to cryptography.

### Constant-time comparison

Code that compares a user-provided value with a reference value to check
the correctness of credentials or message authentication code (MAC)
MUST in any case take a constant execution time.

This code example taken from the java.security.MessageDigest.isEquals
illustrates how to write a time-constant comparison:

	public static boolean isEqual(byte[] digesta, byte[] digestb) {
		if (digesta.length != digestb.length) {
			return false;
		}
		int result = 0;

		// time-constant comparison
		for (int i = 0; i < digesta.length; i++) {
			result |= digesta[i] ^ digestb[i];
		}
		return result == 0;
	}
