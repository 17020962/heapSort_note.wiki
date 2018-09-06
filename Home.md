#include<iostream>

using namespace std;

void swap(int &a, int &b){
	int temp;
	temp = a;
	a = b;
	b = temp;
}

void xuatMang(int a[], int n){
	for(int i = 1; i<=n; i++){ 
		cout<<a[i]<<" ";
	}
}

void heapSort(){
	int n = 11;
	
	int a[50] = {0,15,12,13,50,45,4,8,30,43,3,1};
	
	int j,i,ok,h,k;
	for(h = n/2; h>=1; h--){
		i = h;
		ok = 0;
		while((i<=n/2) && !ok){
			if(i == n/2 && 2*i == n){//trường hợp gốc trong chỉ có một lá(lá đó là phần tử cuối cùng của mảng hiện thời)
				j = 2*i;
			}
			else{
				if(a[2*i]<a[2*i+1]){
					j = 2*i;
				}
				else{
					j = 2*i+1;
				}
			}
			if(a[i]>a[j]){
				swap(a[i],a[j]);
				i = j;//tại sao lại có dòng này??? vì: khi viết như vậy sẽ có tới 2 tác dụng
// tác dụng một: mình duyệt cây hiện tại ở một cái gốc trong a[n/2] sau khi thay đổi nó sẽ kết thúc vòng lắp
// tác dụng hai: mình duyệt cây hiện tại ở gốc trong mà a[i] sau dòng lệnh này i <= n/2 thì vòng lắp tiếp tục khi đó nó sẽ xuất hiện hiện tượng đệ quy và thay đổi cây cho đến khi xuất hiện cây nhị phân sắp xếp tăng dần tầng thì mới thôi
			}
			else{
				ok = 1;
			}
		}
	}
	
	for(k = n; k>=2; k--){
			swap(a[k],a[1]);
			i = 1; ok = 0;
			while((i<=(k-1)/2)&&!ok){
				if(i==(k-1)/2&&2*i==k-1) j = 2*i;
				else{
					if(a[2*i]<a[2*i+1]){
						j = 2*i;
					}
					else{
						j = 2*i+1;
					}
				}
				if(a[i]>a[j]){
					swap(a[i],a[j]);
					i = j;
				}
				else{
					ok = 1;
				}
			}
		}
		
	xuatMang(a,n);
	
}




int main(){
	
	heapSort();	
	
	//xuatMang(a,n);
	
	
	return 0;
	
}
