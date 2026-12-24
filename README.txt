FOJDAR TRANSPORT  -  LR (Bilty) Software
SSG Softech Solution

LAPTOP PAR CHALANA (Windows)
1. Python 3.10 ya naya install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. ZIP ko extract karein, FojdarLR folder kholein.
3. run.bat par double-click karein. Pehli baar internet chahiye (2-5 minute).
   Notepad khulega: GEMINI_API_KEY daalkar save karein (sirf voice ke liye chahiye).
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.
5. "Shortcut to Desktop.bat" chalane se Desktop par "Fojdar LR" ka icon ban jaata hai.

ONLINE (Streamlit Cloud)
- Saari files GitHub par daalein (secrets.toml kabhi nahi). Pehle SUPABASE_SETUP.txt padhein, warna LR restart par mit jaayengi.

LR BANANA
- Mic se bolein, voice file daalein ya type karein > "Form bharein" > check karein > "Save + PDF" ya "Save + Print".
- Consignor, Consignee, From, To aur Truck - sab ke dropdown hain. Ek baar daala naam agli baar dropdown mein aata hai.
- Rate daalte hi Freight ban jaata hai: Per Package, Per KG, Per MT ya Fixed.
- Hamali, S.C., Other C., P.F., B.C. alag khaane mein. Total = Freight + ye sab.
- Freight type To Pay / Paid / TBB: LR ke daayein column ki heading mein wahi chhapta hai.
- Weight Charged khaali chhodein to sirf unit (KG / MT) chhapega; alag charged weight ho to likh dein.
- Truck No., Invoice No., PO No. aur party GSTIN chhapi LR book mein nahi hain. Bhare hon to LR par chhoti line mein aate hain.
- LR number 6927 se shuru hai. Badalna ho to Company Details > "Pehla LR number".
- Copies: Consignor, Consignee, Driver, Transporter (ya sirf 1). Naam Company Details mein badal sakte hain.

TRUCK REPORT
- Menu > "Truck Report" > truck number chunein. Us truck ki aakhri loading ki saari LR apne aap dikhti hain.
- "Ek din", "Kab se - Kab tak" ya "Sab" chun sakte hain.
- Dikhta hai: har LR ka maal, packages, weight, amount; kis jagah kitna maal utarna hai; driver ko kitni To Pay vasooli karni hai.
- PDF, Excel aur Print teeno. PDF par loading wale aur driver ke sign ki jagah hai.
- Booking ke waqt truck pata na ho to LR bina truck ke save karein. Baad mein isi page par
  "Booking ho chuki LR ko truck mein load karein" se ek saath kai LR par truck number aur loading date laga dein.

BAAKI FEATURES
- Saved LR: khojein, edit karein, dobara PDF / print.
- Bill: ek LR ya kai LR ka ek bill, GST (RCM 5%) ya Non GST. LR ke Hamali wagairah bill ki rakam mein jude aate hain.
- Saved Bills, Parties (GSTIN + address ek baar), LR Register (Excel), Reports (Day-wise / Month-wise Excel).
- QR: scan karne par wahi LR / bill khulta hai (Company Details mein App ka online link daalna hoga).
- WhatsApp par PDF: WHATSAPP_SETUP.txt. Password: "Password" page.

PEHLI BAAR YE BHAREIN (Company Details page)
- Bank details (bill par chhapti hain; khaali ho to nahi chhapti).
- Digital signature aur rubber stamp ki photo.
- Bill number ka prefix aur pehla bill number.

BACKUP: laptop par saara data lr.db file mein hai - ise copy karke rakhein.
UPDATE: sirf app.py badlein. lr.db aur .streamlit\secrets.toml ko na chhedein.
