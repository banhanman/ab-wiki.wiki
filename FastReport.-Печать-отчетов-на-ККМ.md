Пример простого отчета

![image](https://github.com/user-attachments/assets/7aadcea7-b919-454e-b6bf-20a58db672ad)

SQL-запрос к таблице товаров

![image](https://github.com/user-attachments/assets/9a9fd095-058a-481d-a4e2-a89e6392cf85)

Простой код подключения библиотеки драйвера ККМ

![image](https://github.com/user-attachments/assets/1c0543b6-f493-46ec-a3e1-a6572dda0263)

var

KKM: variant;

function Connect2KKM(var KKM: Variant): integer;

begin

KKM := CreateOleObject('AddIn.FprnM8');

KKM.ShowProperties();

KKM.DeviceEnabled := 1;

end;

procedure frxReportOnStartReport(Sender: TfrxComponent);

begin

Connect2KKM(KKM);

end;

procedure MasterData1OnBeforePrint(Sender: TfrxComponent);

begin

KKM.Caption := 'код товара: ' + IntTostr(<Товары."CODE">);

KKM.TextWrap := 1;

KKM.PrintString();

KKM.Caption := 'наименование: ' + <Товары."NAME">;

KKM.TextWrap := 1;

KKM.PrintString();

KKM.Caption := ' ';

KKM.PrintString();

end;

procedure ReportTitle1OnAfterPrint(Sender: TfrxComponent);

begin

KKM.Caption := Memo1.Text;

KKM.TextWrap := 1;

KKM.PrintString();

end;

begin

end.

Данные для подключения ККМ можно брать как напрямую из таблиц БД, так и из реестра

Результат работы отчета

Печать на чековой ленте ККМ