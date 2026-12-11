# File Integrity Verification Using SHA-256

## HCL Project

### 1. Project Description
This project demonstrates File Integrity Verification using the SHA-256 cryptographic hash algorithm.

It helps detect unauthorized modifications in files by comparing the original hash value with the newly generated hash value.

### 2. Objectives
- Understand file integrity verification.
- Generate SHA-256 hash values.
- Store original checksum values.
- Detect unauthorized file modifications.
- Restore the original file using a backup.

### 3. Technologies Used
- Operating System: macOS
- Command Line: Terminal
- Hash Algorithm: SHA-256
- Utility: shasum
- Version Control: Git and GitHub

### 4. Commands Used
- mkdir – Create directory.
- cd – Change directory.
- pwd – Display current directory.
- printf – Create or modify file content.
- cat – Display file contents.
- cp – Copy files.
- ls – List files.
- shasum -a 256 – Generate SHA-256 hash.
- shasum -a 256 -c – Verify checksum.

### 5. Practical Demonstration
1. Created a sample text file.
2. Generated its SHA-256 hash.
3. Stored the original checksum.
4. Verified the original file.
5. Modified the file to simulate tampering.
6. Detected the modification using checksum verification.
7. Restored the original file and verified it again.

### 6. Results
- Original file verification: OK
- Modified file verification: FAILED
- Restored file verification: OK

### 7. Conclusion
This project demonstrates how SHA-256 hash verification can detect unauthorized changes in files and help maintain data integrity.

**Project Type:** HCL Practical Project