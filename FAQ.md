## Welcome to the NppOpenAI FAQ!

### Below I’ve tried to collect _Frequently Asked Questions_ related to the plugin and possible solutions

***

### **Question:** I’ve an old, buggy NppOpenAI release! How should I update?

**Answer:** If the [latest NppOpenAI release](https://github.com/Krazal/nppopenai/releases/latest) is newer than the available version in `Notepad++ » Plugins » Plugins Admin`, you may try installing the latest version manually.

1. Open Notepad++ and click `?` menu » About Notepad++ (F1)
2. Check out if you’re using the 32-bit or 64-bit version of N++ (see the image below)
3. Download the appropriate NppOpenAI ZIP file from the [latest release](https://github.com/Krazal/nppopenai/releases/latest), e.g.:
    * In case of 32-bit Notepad++: https://github.com/Krazal/nppopenai/releases/download/v0.4.0.0/NppOpenAI_x86.zip
    * In case of 64-bit Notepad++: https://github.com/Krazal/nppopenai/releases/download/v0.4.0.0/NppOpenAI_x64.zip
4. Close Notepad++
5. Unzip the files to the plugin folder, e.g. `C:\Program Files (x86)\Notepad++\plugins\NppOpenAI\` with overwriting the existing ones
6. Try to reopen Notepad++

If you get an error message and/or Notepad++ crashes, please try to remove the `NppOpenAI.ini` config file and/or create an empty `NppOpenAI_instructions` file (without extension) with UTF-16 LE BOM encoding _(last option in the Encoding menu)._

![Notepad++ About window](https://private-user-images.githubusercontent.com/8446933/301121556-1fde30e2-c917-42b5-8f3d-4adf09515fb9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjMwNDA0NzksIm5iZiI6MTcyMzA0MDE3OSwicGF0aCI6Ii84NDQ2OTMzLzMwMTEyMTU1Ni0xZmRlMzBlMi1jOTE3LTQyYjUtOGYzZC00YWRmMDk1MTVmYjkucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgwNyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MDdUMTQxNjE5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZDQwMDYxOGRmNTc3ZDM4ZGUzOGJmYTI4NTllYWZlYTRjNzNiNjY0ZjgxOWVjMGU5NDM5MDBkMzQ4NzQ3ZmRlMSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.xOPM8iH70if7NbIWzhwBibsacU8FU6EMBO62ipxo8O8)

***

### **Q:** [TIP] How can I use OpenAI to e.g. optimize my code, translate the selected text etc.?

**A:** Use [instructions](https://github.com/Krazal/nppopenai?tab=readme-ov-file#how-to-configure)! Click `Plugins » NppOpenAI » Edit Instructions` and enter the required text e.g. “Please optimize the PHP code I send. Return the optimized code only.”

There are some useful scenarios:

![Please translate the received text into english](https://community.notepad-plus-plus.org/assets/uploads/files/1705567112598-instructions_example_1.png)

![Please create a PHP function based on the received text without other comments](https://community.notepad-plus-plus.org/assets/uploads/files/1705567112837-instructions_example_2.png)

![Please recommend alternatives for the text you received](https://community.notepad-plus-plus.org/assets/uploads/files/1705567112940-instructions_example_3.png)

***

### **Q:** How to fix OpenAI’s error response: “The model `gpt-4` does not exist or you do not have access to it”?

**A:** This may probably caused by some misconfiguration.

1. Open `Plugins » NppOpenAI » Edit Config` menu
2. Update `model` setting. Currently recommended: `model=gpt-4o-mini`
3. Save the `NppOpenAI.ini` file
3. Load your settings: `Plugins » NppOpenAI » Load Config`

***

### **Q:** What’s this warning: “The selected text is too long. Please select a text shorter than 2048 characters”?

**A:** Unfortunately this is a Notepad++ limitation (bug?) as described in [#22](https://github.com/Krazal/nppopenai/issues/22) issue. However a workaround may work, if you enable chat (`Plugins » NppOpenAI » Chat: off`) and try to send your request in more steps (messages) completed with the appropriate [instructions](https://github.com/Krazal/nppopenai?tab=readme-ov-file#how-to-configure).

***

### **Q:** How to fix OpenAI’s error response: “You exceeded your current quota…”?

**A:** Unfortunately OpenAI has a one-time “free tier” (trial?) mode which is available only for a few months after registration: https://community.openai.com/t/understanding-api-limits-and-free-tier/498517

However you may use Ollama or PrivateGPT on localhost, but their availability has not been tested directly with NppOpenAI. To configure NppOpenAI for local use please see the next question.

***

### **Q:** Can I use localhost AI systems, like Ollama or PrivateGPT?

**A:** Officially these systems are not supported, but e.g. you can use a PHP proxy to handle requests and responses. For more information and example code see the [#23](https://github.com/Krazal/nppopenai/issues/23) issue. For PrivateGPT use the `8001` port, like: `$ollama_url = 'http://localhost:8001/v1/chat/completions';` — for more information see the [Python SDK for PrivateGPT API](https://github.com/zylon-ai/pgpt-python).

***

### **Q:** Does NppOpenAI support other plugins, like Python Script or NppExec?

**A:** Currently not, but a task has been added to the [Project](https://github.com/users/Krazal/projects/1/views/1?pane=issue&itemId=64054670) of the plugin.

*** 

### **Q:** Does NppOpenAI support context (like previous paragraphs), multiple responses ([choices](https://platform.openai.com/docs/api-reference/completions/object#completions/object-choices)) etc.?

**A:** No, it doesn’t, but a GUI (config) for better UX is planned, and I’ve some ideas in my mind. ;)