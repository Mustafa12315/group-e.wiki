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
4. Create /opt/diskmon/diskmon.sh
5. Create dedicated diskmon system user
6. Configure /etc/diskmon.env
7. Implement restart policy and least privilege
8. Enable, start, validate logs, and test restart behaviour.
9. Perform journalctl queries and document findings.
10. Clean up and restore server to baseline.