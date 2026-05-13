# llama.cpp
[llama](https://github.com/ggml-org/llama.cpp/discussions/16938)

## Install

    winget install llama.cpp

## Run model

    llama-server -hf ggml-org/gemma-4-E2B-it-GGUF:Q8_0 -c 4096
    llama-server -hf ggml-org/gemma-4-E2B-it-GGUF:BF16

    llama-server -hf ggml-org/Qwen2.5-Coder-7B-Instruct-Q8_0-GGUF:Q8_0

    llama-server -hf ggml-org/Qwen2.5-Coder-3B-Instruct-Q8_0-GGUF:Q8_0
    llama-server -hf ggml-org/Qwen2.5-Coder-3B-Q8_0-GGUF:Q8_0 -c 8192 --threads 6 --n-gpu-layers 0


    llama-server -m qwen2.5-coder-7b-instruct-q4_k_m.gguf --host 0.0.0.0 --port 8080 -c 8192 --threads 6 --n-gpu-layers 0

    llama-server -hf NousResearch/Hermes-3-Llama-3.1-8B-GGUF:Q8_0
    llama-cli -hf NousResearch/Hermes-3-Llama-3.1-8B-GGUF:Q8_0

# Youtube Resource 

[Agent Harness](https://youtu.be/yD79OAd4O1k?si=URPrxYUbj9K83S4B)


## How to use Context in VS Code
Once you save the file, you can trigger these in the Continue chat panel:

- **@codebase**: Scans your entire project folder (uses local embeddings).

- **@file**: Allows you to pick a specific file to discuss. (using @file is much more efficient for your 16GB RAM than @codebase, as it only targets the exact information you need without overloading the model's memory.)

- **@terminal**: Sends the current output of your VS Code terminal to the model.

- **@docs**: Allows you to index online documentation (like the llama.cpp or Continue docs) so the model can read them.

## *ส่วนประกอบหลักของ Harness*

### Context Management: 
การจัดการบริบทไม่ให้ล้นหรือฟุ้งซ่าน ด้วยเทคนิคเช่น Compaction หรือการเลือกใช้ Tools เท่าที่จำเป็น
### Memory: 
มีทั้งรูปแบบ In-context, File System, และ Retrieval เพื่อให้ Agent จำสถานะงานได้ต่อเนื่อง
### Observability & Reliability: 
ระบบที่ตรวจสอบได้ว่าเกิดข้อผิดพลาดที่จุดไหน (โมเดล, Tools, หรือคำสั่ง)
### Permission & Security: 
การกำหนดสิทธิ์ที่ปลอดภัย (Safe default) และการมี Human-in-the-loop เพื่อยืนยันการเปลี่ยนแปลงโค้ด