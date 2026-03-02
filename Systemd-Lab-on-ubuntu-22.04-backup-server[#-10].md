Tasks:
1. Verify PID 1 and explore existing unit files.

<img width="342" height="47" alt="image" src="https://github.com/user-attachments/assets/c8d84b1d-0a2d-40a4-b974-375b7617ec6c" />
<img width="573" height="1013" alt="image" src="https://github.com/user-attachments/assets/beafe6bd-0d87-4a01-adcf-249ca9b72d00" />

2. Create, register, test, and remove a basic hello.service.

<img width="384" height="60" alt="image" src="https://github.com/user-attachments/assets/5ecd57d7-e575-4936-a88a-0725e313eea0" />
<img width="513" height="79" alt="image" src="https://github.com/user-attachments/assets/2684a6fc-1857-4e3a-936b-83df91342867" />
<img width="462" height="173" alt="image" src="https://github.com/user-attachments/assets/cf98c7da-44a8-4d8d-bc19-dd8dc3616dbc" />

Register/Start and Inspect

<img width="796" height="356" alt="image" src="https://github.com/user-attachments/assets/dee8a2be-7113-4d9c-bec0-270be12991bf" />
<img width="531" height="120" alt="image" src="https://github.com/user-attachments/assets/6c8dac30-9c83-4a63-9f4a-d125cead0102" />
<img width="821" height="90" alt="image" src="https://github.com/user-attachments/assets/b0d2cccd-781c-45d7-b32b-1687fc5610b5" />

Stop

<img width="738" height="269" alt="image" src="https://github.com/user-attachments/assets/e9d9d4af-85a9-4a6e-b032-c61816d7ac71" />
<img width="806" height="468" alt="image" src="https://github.com/user-attachments/assets/3ffdceeb-4eb4-481c-84e1-278ba30df326" />
<img width="503" height="95" alt="image" src="https://github.com/user-attachments/assets/af5e283e-be9e-42f5-80ee-630d6cdf5958" />

3. Deploy production-style diskmon.service:
. Create /opt/diskmon/diskmon.sh

<img width="819" height="625" alt="image" src="https://github.com/user-attachments/assets/87af6153-6133-4335-9866-ab55e67833c3" />

. Create dedicated diskmon system user
<img width="607" height="79" alt="image" src="https://github.com/user-attachments/assets/f3847af3-7ff3-4545-a92e-c6211442db1f" />

. Configure /etc/diskmon.env

<img width="486" height="133" alt="image" src="https://github.com/user-attachments/assets/2b48659b-8af5-4bb1-9b02-5868cdc922c9" />

. Implement restart policy and least privilege

<img width="819" height="625" alt="image" src="https://github.com/user-attachments/assets/87af6153-6133-4335-9866-ab55e67833c3" />
<img width="522" height="28" alt="image" src="https://github.com/user-attachments/assets/212d3bd0-7a51-4f83-ac67-eaeaab4fcd13" />
<img width="429" height="468" alt="image" src="https://github.com/user-attachments/assets/e202f1dd-5dc2-4073-963a-89d307b1d0e7" />

8. Enable, start, validate logs, and test restart behaviour.

<img width="776" height="312" alt="image" src="https://github.com/user-attachments/assets/f1089d1c-b347-4ef5-a924-8499a96fccf2" />
<img width="723" height="60" alt="image" src="https://github.com/user-attachments/assets/fb19402b-a7c8-4667-9829-9ee3b1a64caf" />
<img width="763" height="236" alt="image" src="https://github.com/user-attachments/assets/c5e9c374-69f0-4817-b68d-7deaccd95270" />

9. Perform journalctl queries and document findings.

<img width="797" height="372" alt="image" src="https://github.com/user-attachments/assets/b0b95954-171f-4f24-a94f-bd8fe39c17cf" />
<img width="737" height="279" alt="image" src="https://github.com/user-attachments/assets/b35dab8a-83bb-4c8a-a1b3-855adbdf4ed2" />
<img width="784" height="244" alt="image" src="https://github.com/user-attachments/assets/d8c36b7d-e3cd-4bc9-bc4c-3ae7a3ff9d22" />


10. Clean up and restore server to baseline.
<img width="456" height="68" alt="image" src="https://github.com/user-attachments/assets/8015acb5-f9d0-47ac-a9d0-6baa758780f1" />
<img width="521" height="51" alt="image" src="https://github.com/user-attachments/assets/138ed556-233b-4ae2-8476-5f2c2434e909" />
