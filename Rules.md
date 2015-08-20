# CodeFray Rules

1. All source code must be yours; no section of submitted source code may be copied from any location, unless it was written from scratch by you or one of your teammates. Common algorithms must be implemented by your team, however their code may reflect the work of others who have developed said algorithm or ported them to Java.


2. At no time should one team use, obtain, or see the code of another team, until the contest is deemed closed. During the contest, the use of GitHub repositories is not allowed, because all GitHub free repositories are public. BitBucket offers free private git repositories.


3. Code must be submitted and sealed within a single jarfile. All Java classfiles must be compiled before submission. Raw filetypes other than .java are allowed within the jar. All code submitted must be your work. See Rule 1.


4. Your code may not access any third-party software, bundles, APIs, or libraries. No Java APIs or libraries may be used by your submitted code, except the CodeFray API. In addition, your code is not to access any native libraries and is not to interfere, run code on, or call results from any platform other than the Java Virtual Machine, including machine code. In short, you may not run or access any software outside of the VM itself.

5. Only Java’s included libraries (included in the Oracle VM, version 8) and the official CodeFray API may be accessed by your code. However, there are some exceptions to this rule:
  - At no point are reflection or similar tools to be used to interact with restricted classes.
  - At no point should your code make changes to the filesystem.
  - At no point should your code include a Thread.sleep() call or any other blocking operation (including an infinite loop).
  - At no point should your code create or terminate a thread directly.
  - At no point should your code create a GUI or render anything to the screen directly.
  - At no point may you access the inner classes of CodeFray; the only CodeFray classes you may access are the ones included in the CodeFray API. 
  - At no point may you access networking APIs from your code (this includes anything that sends or receives data over an internet connection).
