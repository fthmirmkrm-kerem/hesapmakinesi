# hesapmakinesi
c++ ta 4 işlemli hesap makinesi
#include <iostream>
#include <string>
using namespace std;

int toplama(int sayi1, int sayi2) {
	return sayi1+ sayi2;
}

int cikarma(int sayi1, int sayi2) {
	return sayi1- sayi2;
}

int carpma(int sayi1, int sayi2) {
	return sayi1* sayi2;
}

int bolme(int sayi1, int sayi2) {
	return sayi1/ sayi2;
}

int main() {
	string islemler[4]= {"topla","cikar","bol","carp"};
	cout<<"lutfen yapmak istediginiz islemi secin"<<endl;
	for(int i=0; i<4;i++) {
		cout<<islemler[i]<<endl;
	}
	string secilenIslem;
	cin>> secilenIslem;
	int sayi1;
	int sayi2;
	if(secilenIslem==islemler[0]) {
		cin>>sayi1;
		cin>>sayi2;
		cout<<"Sonuc="<<toplama(sayi1,sayi2)<<endl;

	}

	else if(secilenIslem==islemler[1]) {
		cin>>sayi1;
		cin>>sayi2;
		cout<<"Sonuc="<<cikarma(sayi1,sayi2)<<endl;

	}

	else if(secilenIslem==islemler[2]) {
		cin>>sayi1;
		cin>>sayi2;
		cout<<"Sonuc="<<bolme(sayi1,sayi2)<<endl;

	}


	else if(secilenIslem==islemler[3]) {
		cin>>sayi1;
		cin>>sayi2;
		cout<<"Sonuc="<<carpma(sayi1,sayi2)<<endl;

	}

	else {
		cout<<"hatali giris.";
	}
	return 0;
	
}
