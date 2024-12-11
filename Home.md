public class Main extends Jframe {
	public Main () {
		setContentPane(MainPanel);
		setTitle("Simples GUI App");
		setDefaltCloseOperation(EXIT_ON_CLOSE);
		setSize(300,200);
		setLocationRelativeTo(null);
		setVisible(true);
		clickMeButton.addActionListener(new ActionListener() {
			@Override
			public void actionPerformed(ActionEvent e) {
				String firstName = textField1.getText();
				JOptionPane.showMessegeDialog(Main.this, "Welcome: " + firstName);
});
	}

psvm = public static void main (String[] args) {
		new Main();
	}
}

Jlabel = ao que aparece escrito no visor
JTextField = aba para digitar
Nomear Jpanel em MainPanel
